# bookclerk_plugin_abi::db_stream_pipe

Incremental streamed execute replies.

[`crate::db_stream`](db_stream.md) defines the frames of an `executeStreamed` reply.
This module moves them without holding a whole reply at either end:

- [`execute_stream_channel`](#execute_stream_channel) gives an adapter an [`ExecuteStreamWriter`](#executestreamwriter)
  that sends frames as the engine produces rows, through a channel of
  [`DB_STREAM_BUFFERED_FRAMES`](#db_stream_buffered_frames) frames. A slow reader makes the writer
  wait (backpressure), and a reader that goes away makes every later
  send fail, so the producer stops and releases what it holds.
- [`ExecuteFrames`](#executeframes) hands a receiver the frames one at a time as they
  arrive, rows included, under the session's budget and, optionally, a
  deadline that bounds the stream's whole life.
- [`ExecuteStreamRelay`](#executestreamrelay) (and [`ExecuteStream::validated`](db_stream.md#executestreamvalidated)) forwards a
  stream from an untrusted producer frame by frame, passing on only
  frames the decoder accepted and ending a broken stream with one `Err`
  frame, so whoever reads the relayed bytes never sees a partial frame
  or a frame out of sequence.

Every reader here runs the same sans-IO [`ExecuteStreamDecoder`](db_stream.md#executestreamdecoder) as the
fuzz target, so validation does not depend on how the bytes are split.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ExecuteStreamWriter`](#executestreamwriter) | struct | The producer half of `execute_stream_channel`. |
| [`EncodedRows`](#encodedrows) | struct | `Rows` frames encoded by `ExecuteStreamWriter::encode_rows`, not sent yet. |
| [`ExecuteFrames`](#executeframes) | struct | A streamed reply read one frame at a time, as it arrives. |
| [`ExecuteStreamRelay`](#executestreamrelay) | struct | Forwards a streamed reply frame by frame, passing on only what the decoder accepted. |
| [`stream_deadline_unix_ms`](#stream_deadline_unix_ms) | function | The deadline a stream opened now is held to: the request's own `deadline_unix_ms`, or `DB_STREAM_MAX_LIFE` from now when it set none (`0`) or a later one. |
| [`execute_stream_channel`](#execute_stream_channel) | function | A bounded channel for one streamed reply: the producer half and the `ExecuteStream` its reader takes. |
| [`DB_STREAM_WINDOW_BYTES`](#db_stream_window_bytes) | constant | Window, in bytes, a receiver pulls a database stream in: one scalar. |
| [`DB_STREAM_BUFFERED_FRAMES`](#db_stream_buffered_frames) | constant | Frames an `ExecuteStreamWriter` may have sent that the reader has not taken yet. Past it the writer waits, which is the backpressure a slow reader puts on the producer. |
| [`DB_STREAM_MAX_LIFE`](#db_stream_max_life) | constant | Longest an open stream lives when its request set no deadline, so a reader that holds a stream without reading cannot keep an adapter's transaction, lane or buffer, or a host's stream slot, forever. |

## Structs

### ExecuteStreamWriter

```rust
pub struct ExecuteStreamWriter {
    /* private fields */
}
```

The producer half of [`execute_stream_channel`](#execute_stream_channel).

Frames go out in the order of the calls: [`Self::head`](#executestreamwriterhead), then for each
statement [`Self::statement`](#executestreamwriterstatement) and its [`Self::rows`](#executestreamwriterrows), then [`Self::end`](#executestreamwriterend)
once the batch committed, or [`Self::fail`](#executestreamwriterfail) at any point. Each call
waits while the reader is [`DB_STREAM_BUFFERED_FRAMES`](#db_stream_buffered_frames) frames behind and
fails with `cancelled` once the reader has gone away. Dropping the
writer without `end` or `fail` ends the stream without a final frame,
which the reader reports as `unavailable`.

#### ExecuteStreamWriter::head

```rust
pub async fn head(&self, operation_id: &str, statement_count: u32) -> Result<()>
```

Sends the `Head` frame.

##### Arguments

* `operation_id` - Echo of the request `operationId`.
* `statement_count` - Statements the reply will carry.

##### Errors

`cancelled` when the reader has gone away, or the frame's encoding
error.

#### ExecuteStreamWriter::statement

```rust
pub async fn statement(
    &self,
    index: u32,
    columns: &[DbColumn],
    rows_affected: u64,
) -> Result<()>
```

Sends the `Statement` frame that opens statement `index`.

##### Arguments

* `index` - Request statement index, `0`-based.
* `columns` - The statement's result columns.
* `rows_affected` - Rows a mutation changed (`0` for a read).

##### Errors

`cancelled` when the reader has gone away, or the frame's encoding
error.

#### ExecuteStreamWriter::rows

```rust
pub async fn rows(&self, rows: &[DbRow]) -> Result<u64>
```

Sends `rows` of the open statement as one or more `Rows` frames.

##### Returns

The encoded bytes sent, for the producer's budget.

##### Errors

`cancelled` when the reader has gone away, or an encoding error (a
TEXT cell carrying U+0000).

#### ExecuteStreamWriter::encode_rows

```rust
pub fn encode_rows(rows: &[DbRow]) -> Result<EncodedRows>
```

Encodes `rows` as the `Rows` frames [`Self::send_rows`](#executestreamwritersend_rows) sends, so a
producer can check their size against its budget before any of them
leaves.

##### Errors

An encoding error (a TEXT cell carrying U+0000).

#### ExecuteStreamWriter::send_rows

```rust
pub async fn send_rows(&self, rows: EncodedRows) -> Result<u64>
```

Sends rows [`Self::encode_rows`](#executestreamwriterencode_rows) encoded, in order.

##### Returns

The encoded bytes sent.

##### Errors

`cancelled` when the reader has gone away.

#### ExecuteStreamWriter::end

```rust
pub async fn end(self, timing: &DbTiming) -> Result<()>
```

Sends the final `End` frame: the batch committed.

##### Errors

`cancelled` when the reader has gone away, or the frame's encoding
error.

#### ExecuteStreamWriter::end_by

```rust
pub async fn end_by(self, timing: &DbTiming, deadline: Instant)
```

[`Self::end`](#executestreamwriterend), unless the reader leaves no room for the frame before
`deadline`: the stream then ends with `deadline_exceeded` instead,
after the frames already sent.

##### Arguments

* `timing` - The batch's timing.
* `deadline` - When the reader must have room for the frame.

#### ExecuteStreamWriter::reply

```rust
pub async fn reply(self, reply: &ExecuteReply) -> Result<()>
```

Frames a whole `reply` (head, statements, rows, end), as an adapter
does with a reply it had to finish before answering, such as a
batch that writes.

##### Errors

As [`Self::rows`](#executestreamwriterrows).

#### ExecuteStreamWriter::reply_by

```rust
pub async fn reply_by(self, reply: &ExecuteReply, deadline: Instant)
```

[`Self::reply`](#executestreamwriterreply), unless the reader does not take every frame before
`deadline`: the stream then ends with `deadline_exceeded` after the
frames already sent.

##### Arguments

* `reply` - The finished reply.
* `deadline` - When the reader must have taken the last frame.

#### ExecuteStreamWriter::fail

```rust
pub fn fail(self, err: &PluginError)
```

Ends the stream with an `Err` frame carrying `err`, after every frame
already sent. Never waits, so a producer can always fail, even while
a slow reader has the channel full.

#### ExecuteStreamWriter::is_closed

```rust
pub fn is_closed(&self) -> bool
```

True once the reader has gone away.

#### ExecuteStreamWriter::closed

```rust
pub async fn closed(&self)
```

Resolves once the reader has gone away, so a producer waiting on the
engine can stop without waiting for its next send.

Implements: `Debug`

### EncodedRows

```rust
pub struct EncodedRows {
    /* private fields */
}
```

`Rows` frames encoded by [`ExecuteStreamWriter::encode_rows`](#executestreamwriterencode_rows), not sent
yet.

#### EncodedRows::bytes

```rust
pub fn bytes(&self) -> u64
```

Total encoded bytes of the frames.

Implements: `Debug`

### ExecuteFrames

```rust
pub struct ExecuteFrames {
    /* private fields */
}
```

A streamed reply read one frame at a time, as it arrives.

Rows are handed out once and not kept, so a reader walks a result of
any size within the session budget while holding about one window.
After the final frame, or after the first error, [`Self::next`](#executeframesnext)
returns `None`.

#### ExecuteFrames::new

```rust
pub fn new(stream: ExecuteStream, limits: ExecuteStreamLimits) -> Self
```

Reads `stream` frame by frame under `limits`.

#### ExecuteFrames::with_deadline

```rust
pub fn with_deadline(self, deadline_unix_ms: u64) -> Self
```

Bounds the stream's life: a read still waiting at `deadline_unix_ms`
fails with `deadline_exceeded` and drops the source, which cancels
the producer (`0` = no deadline).

#### ExecuteFrames::next

```rust
pub async fn next(&mut self) -> Option<Result<ExecuteStreamFrame>>
```

The next frame.

An adapter's `Err` frame is returned as `Some(Err(..))`, like a
decode failure, a budget overrun, a read failure, a stream that
ends before its final frame and a passed deadline.

##### Returns

`None` after the `End` frame or the first error.

#### ExecuteFrames::collect

```rust
pub async fn collect(self) -> Result<ExecuteReply>
```

Reads to the end and reassembles the reply, keeping every row (for
callers that need the whole result).

##### Errors

The first error [`Self::next`](#executeframesnext) returns.

Implements: `Debug`

### ExecuteStreamRelay

```rust
pub struct ExecuteStreamRelay {
    /* private fields */
}
```

Forwards a streamed reply frame by frame, passing on only what the
decoder accepted.

Feed it the bytes as they arrive; it appends the bytes of every frame it
accepted, whole, to the output, and holds back a frame still arriving.
The first error ends the relay: the caller ends its output with one `Err`
frame ([`encode_execute_stream_error`](db_stream.md#encode_execute_stream_error)), which a reader accepts at any
frame boundary. The decoder keeps no rows, so the relay holds at most one
frame.

#### ExecuteStreamRelay::new

```rust
pub fn new(limits: ExecuteStreamLimits) -> Self
```

A relay that holds the stream to `limits`.

#### ExecuteStreamRelay::push

```rust
pub fn push(&mut self, bytes: &[u8], out: &mut Vec<u8>) -> Result<()>
```

Feeds the next bytes and appends the frames they completed to `out`.

##### Errors

The decoder's errors (see [`ExecuteStreamDecoder::push`](db_stream.md#executestreamdecoderpush)). Frames
completed by the same bytes before the failure are not forwarded.

#### ExecuteStreamRelay::is_finished

```rust
pub fn is_finished(&self) -> bool
```

True once the final frame (`End` or `Err`) has been forwarded.

#### ExecuteStreamRelay::finish

```rust
pub fn finish(&self) -> Result<()>
```

Checks the stream ended with its final frame.

##### Errors

`unavailable` when it did not.

Implements: `Debug`

## Functions

### stream_deadline_unix_ms

```rust
pub fn stream_deadline_unix_ms(deadline_unix_ms: u64) -> u64
```

The deadline a stream opened now is held to: the request's own
`deadline_unix_ms`, or [`DB_STREAM_MAX_LIFE`](#db_stream_max_life) from now when it set none
(`0`) or a later one.

### execute_stream_channel

```rust
pub fn execute_stream_channel() -> (ExecuteStreamWriter, ExecuteStream)
```

A bounded channel for one streamed reply: the producer half and the
[`ExecuteStream`](db_stream.md#executestream) its reader takes.

#### Returns

The writer the adapter sends frames through and the stream it answers
`executeStreamed` with.

## Constants

### DB_STREAM_WINDOW_BYTES

```rust
pub const DB_STREAM_WINDOW_BYTES: u32 = MAX_SCALAR_BYTES;
```

Window, in bytes, a receiver pulls a database stream in: one scalar.

Smaller than the general stream window so each open database stream
holds little memory in flight; a frame is about
[`crate::db_stream::STREAM_FRAME_TARGET_BYTES`](db_stream.md#stream_frame_target_bytes), so one window usually
carries a few frames.

### DB_STREAM_BUFFERED_FRAMES

```rust
pub const DB_STREAM_BUFFERED_FRAMES: usize = 4;
```

Frames an [`ExecuteStreamWriter`](#executestreamwriter) may have sent that the reader has not
taken yet. Past it the writer waits, which is the backpressure a slow
reader puts on the producer.

### DB_STREAM_MAX_LIFE

```rust
pub const DB_STREAM_MAX_LIFE: Duration = _;
```

Longest an open stream lives when its request set no deadline, so a
reader that holds a stream without reading cannot keep an adapter's
transaction, lane or buffer, or a host's stream slot, forever.
