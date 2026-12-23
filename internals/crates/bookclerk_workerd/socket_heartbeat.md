# bookclerk_workerd::socket_heartbeat

The timer of one heartbeat the socket broker sends, without I/O.

A guest asks for a heartbeat with `Sockets.setHeartbeat`: a frame, an
interval, the frames that acknowledge a beat and the frames by which the
server asks for one at once. [`Heartbeat`](#heartbeat) decides when a beat is due and
when a missing acknowledgement means the connection is gone; the broker
(`socket_broker`) sleeps, writes and drops the connection. Times are
durations since any fixed moment the caller picks.

The broker knows no protocol: what a beat looks like and what answers it
come from the guest.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Heartbeat`](#heartbeat) | struct | One socket's running heartbeat. |
| [`Beat`](#beat) | enum | What the broker does when it looks at a heartbeat's timer. |
| [`BeatFrame`](#beatframe) | enum | What an incoming frame means to a heartbeat. |

## Structs

### Heartbeat

```rust
pub struct Heartbeat {
    /* private fields */
}
```

One socket's running heartbeat.

#### Heartbeat::start

```rust
pub fn start(spec: SocketHeartbeat, now: Duration, draw: u32) -> Option<Self>
```

Starts a heartbeat.

##### Arguments

* `spec` - What the guest asked for, already checked.
* `now` - The current time.
* `draw` - Any random number; it places the first beat somewhere in
  the first interval, so many sockets reconnecting together do not
  beat together.

##### Returns

The heartbeat, or `None` when the interval is zero.

#### Heartbeat::replace

```rust
pub fn replace(&mut self, spec: SocketHeartbeat) -> bool
```

Replaces what a running heartbeat sends and matches, keeping its
timer. With other `acks`, the beat already sent is no longer judged:
its answer may have come before they could match it.

##### Returns

False, changing nothing, when `spec` has another interval and the
heartbeat must start again.

#### Heartbeat::due

```rust
pub fn due(&self) -> Duration
```

When the next beat is due.

#### Heartbeat::missed_reading

```rust
pub fn missed_reading(&mut self)
```

Records that the broker is not reading the socket, or did not for a
while.

#### Heartbeat::beat

```rust
pub fn beat(&mut self, now: Duration, reading: bool) -> Beat
```

Takes what is due at `now`.

##### Arguments

* `now` - The current time.
* `reading` - Whether the broker is reading the socket.

#### Heartbeat::inbound

```rust
pub fn inbound(&mut self, frame: &SocketFrame) -> BeatFrame
```

Reads one incoming frame.

Implements: `Clone`, `Debug`

## Enums

### Beat

```rust
pub enum Beat {
    Wait,
    Send(SocketFrame),
    Lost,
}
```

What the broker does when it looks at a heartbeat's timer.

**Variants**

- `Wait`: Nothing is due yet, or the socket has no heartbeat.
- `Send`: Send this frame now.
- `Lost`: The last beat was never acknowledged: drop the connection.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### BeatFrame

```rust
pub enum BeatFrame {
    Requested(SocketFrame),
    Acknowledged,
    Other,
}
```

What an incoming frame means to a heartbeat.

**Variants**

- `Requested`: The server asks for a beat: send this frame at once.
- `Acknowledged`: The frame acknowledged a beat; the guest never sees it.
- `Other`: Nothing to do with the heartbeat.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`
