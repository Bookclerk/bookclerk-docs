# bookclerkd_core::embedded

What the desktop window's in-process host marks on the requests it
routes ([`WindowRequest`](#windowrequest), [`as_window`](#as_window)); the host itself lives in the
daemon's `embedded` module.

| Item | Kind | Summary |
| --- | --- | --- |
| [`WindowRequest`](#windowrequest) | struct | Marks a request the window handed to the router. The window refuses pages from other origins itself, before routing, so the cookie CSRF check (`csrf::require_csrf_for_cookie_api`), which compares `Origin` with `integrations.public_origin`, does not apply. Starting to impersonate leaves the patron's own session alone, because the window keeps it sealed for its next launch. Only the embedded host can set the mark: it is a request extension, not a header. |
| [`as_window`](#as_window) | function | Runs `answer` (the router answering one request) as a request of the desktop window's, so `in_window` is true inside it. |
| [`in_window`](#in_window) | function | Whether the request being answered came from the desktop window (see `as_window`). False in a task the handler spawned. |

## Structs

### WindowRequest

```rust
pub struct WindowRequest;
```

Marks a request the window handed to the router. The window refuses
pages from other origins itself, before routing, so the cookie CSRF
check (`csrf::require_csrf_for_cookie_api`), which compares `Origin` with
`integrations.public_origin`, does not apply. Starting to impersonate
leaves the patron's own session alone, because the window keeps it
sealed for its next launch. Only the embedded host can set the mark: it
is a request extension, not a header.

Implements: `Clone`, `Copy`, `Debug`

## Functions

### as_window

```rust
pub async fn as_window<F: Future>(answer: F) -> <F as >::Output
```

Runs `answer` (the router answering one request) as a request of the
desktop window's, so [`in_window`](#in_window) is true inside it.

The window's process may serve browsers over its own listeners at the
same time, so this belongs to the request, not to the process. Like
[`WindowRequest`](#windowrequest), nothing a client sends can set it.

#### Arguments

* `answer` - The router's future for the request.

#### Returns

What `answer` returned.

### in_window

```rust
pub fn in_window() -> bool
```

Whether the request being answered came from the desktop window (see
[`as_window`](#as_window)). False in a task the handler spawned.
