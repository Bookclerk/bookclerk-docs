# bookclerk_tray

In-process system tray for `bookclerkd` (opens the web UI in a browser).

- Linux: a StatusNotifierItem served over `zbus` (no GTK/WebKit)
- Windows / macOS: `tray-icon` with default features disabled (no GTK)

| Item | Kind | Summary |
| --- | --- | --- |
| [`DaemonActions`](#daemonactions) | trait | What the tray asks of the daemon it runs in. Each call may block for as long as the daemon's own work takes. |
| [`SignInTicket`](#signinticket) | struct | A one-time code a browser on this computer signs in with. |
| [`TrayConfig`](#trayconfig) | struct | Configuration for the in-process tray (no child `bookclerkd` process). |
| [`IconRgba`](#iconrgba) | struct | The packaged tray icon as tightly packed RGBA pixels. |
| [`tray_icon`](#tray_icon) | function | Decodes the packaged tray PNG into a StatusNotifierItem ARGB icon. |
| [`icon_rgba`](#icon_rgba) | function | Decodes the packaged tray icon, for a shell that shows a tray of its own. |
| [`run_blocking`](#run_blocking) | function | Run the tray on the current thread until the user chooses Quit tray. |
| [`spawn`](#spawn) | function | Start the tray on a dedicated OS thread (safe beside the Tokio HTTP runtime). |
| [`SharedTrayConfig`](#sharedtrayconfig) | type alias | Shared tray config so the daemon can refresh `base_url` after listen rebinds. |

## Modules

- [`menu`](menu.md): A tray's menu, and how it answers a panel's requests.
- [`sni`](sni.md): A StatusNotifierItem and its menu, served on the session D-Bus.

## Traits

### DaemonActions

```rust
pub trait DaemonActions: Send + Sync {
    fn sign_in_ticket(&self) -> Result<Option<SignInTicket>>;
    fn scan(&self) -> Result<()>;
}
```

What the tray asks of the daemon it runs in. Each call may block for as
long as the daemon's own work takes.

#### DaemonActions::sign_in_ticket

```rust
fn sign_in_ticket(&self) -> Result<Option<SignInTicket>>
```

Makes a one-time sign-in ticket for this computer's browser.

##### Returns

The ticket, or `None` when operator authentication is off and no
sign-in is needed.

##### Errors

When the daemon is stopping.

#### DaemonActions::scan

```rust
fn scan(&self) -> Result<()>
```

Starts a scan of the library's accounts.

##### Errors

When the scan could not be queued.

## Structs

### SignInTicket

```rust
pub struct SignInTicket {
    pub code: String,
    pub expires_in: Duration,
    pub origin: String,
}
```

A one-time code a browser on this computer signs in with.

Not `Debug`, so the code reaches no log.

**Fields**

- `code`: The code `GET /api/auth/tray-handoff?code=` takes, once.
- `expires_in`: How long the code works.
- `origin`: `http://host:port` the link goes on, where only the daemon answers.

### TrayConfig

```rust
pub struct TrayConfig {
    pub base_url: String,
    pub daemon: Arc<dyn DaemonActions>,
}
```

Configuration for the in-process tray (no child `bookclerkd` process).

**Fields**

- `base_url`: The daemon's address in a browser (e.g. `http://localhost:8787`).
- `daemon`: The daemon the tray runs in.

#### TrayConfig::open_ui

```rust
pub fn open_ui(&self) -> Result<()>
```

Opens the daemon web UI in the default browser, signed in.

##### Errors

Returns an error when no sign-in link could be made or no browser
started.

#### TrayConfig::trigger_scan

```rust
pub fn trigger_scan(&self) -> Result<()>
```

Starts a scan of the library's accounts.

##### Errors

Returns an error when the daemon could not queue it.

#### TrayConfig::copy_sign_in_link

```rust
pub fn copy_sign_in_link(&self)
```

Copy a loopback sign-in link to the clipboard (never the durable token).

#### TrayConfig::set_base_url

```rust
pub fn set_base_url(&mut self, base_url: impl Into<String>)
```

Changes the daemon's address after it moved to another port.

##### Arguments

* `base_url` - The daemon's absolute URL in a browser.

Implements: `Clone`, `Debug`

### IconRgba

```rust
pub struct IconRgba {
    pub width: u32,
    pub height: u32,
    pub pixels: Vec<u8>,
}
```

The packaged tray icon as tightly packed RGBA pixels.

**Fields**

- `width`: Pixels per row.
- `height`: Number of rows.
- `pixels`: Four bytes a pixel, row by row from the top left.

Implements: `Clone`, `Debug`

## Functions

### tray_icon

```rust
pub fn tray_icon() -> Icon
```

Decodes the packaged tray PNG into a StatusNotifierItem ARGB icon.

#### Returns

The icon with its size and ARGB pixel bytes.

### icon_rgba

```rust
pub fn icon_rgba() -> IconRgba
```

Decodes the packaged tray icon, for a shell that shows a tray of its own.

### run_blocking

```rust
pub fn run_blocking(config: SharedTrayConfig) -> Result<()>
```

Run the tray on the current thread until the user chooses Quit tray.

#### Arguments

* `config` - Loaded Bookclerk configuration.

#### Returns

The successful result value for this operation.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

### spawn

```rust
pub fn spawn(config: SharedTrayConfig) -> JoinHandle<Result<()>>
```

Start the tray on a dedicated OS thread (safe beside the Tokio HTTP runtime).

#### Arguments

* `config` - Loaded Bookclerk configuration.

#### Returns

The successful result value for this operation.

#### Errors

Returns an error when the underlying I/O, parse, network, or store operation fails.

#### Panics

Panics when an internal invariant does not hold.

## Type aliases

### SharedTrayConfig

```rust
pub type SharedTrayConfig = Arc<Mutex<TrayConfig>>;
```

Shared tray config so the daemon can refresh `base_url` after listen rebinds.
