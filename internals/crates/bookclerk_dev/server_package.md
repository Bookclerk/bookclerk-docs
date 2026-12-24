# bookclerk_dev::server_package

The server's Debian package (`cargo package-server`): the platform bundle
as a systemd service, for a computer without a screen.

## Functions

### package_server

```rust
pub fn package_server(root: &Path, version: &str) -> Result<PathBuf>
```

Packages the server as a Debian package.

Builds the platform bundle ([`package::package_platform`]: the hosts, the
helpers, `workerd` and the platform plugins), adds the web app, the
systemd unit, the `bookclerk` command and the maintainer scripts from
`packaging/server/`, and runs `dpkg-deb`. The package needs no webview,
so it installs on a computer without a screen.

#### Arguments

* `root` - Cargo workspace root directory.
* `version` - Version of the package and the platform plugins' receipts.

#### Returns

The package, under `target/release/bundle/server/`.

#### Errors

Returns an error on another platform than 64-bit Linux, or when the
platform build, a copy, `dpkg-shlibdeps` or `dpkg-deb` fails.
