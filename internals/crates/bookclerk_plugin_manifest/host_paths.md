# bookclerk_plugin_manifest::host_paths

Where a `[capabilities.host_files]` path points, and the places no plugin
may read on any operating system.

A path is written the same way on every host, like a Flatpak filesystem
permission:

- `~/<path>` is under the host user's home;
- `xdg-config`, `xdg-data`, `xdg-cache`, `xdg-documents`, `xdg-download`
  and `xdg-music`, optionally followed by `/<path>`, are under that
  folder as the host's operating system names it (XDG on Linux, the
  `~/Library` folders on macOS, the known folders on Windows);
- `/<path>` is an absolute path on Linux or macOS, and `C:/<path>` (any
  drive letter) one on Windows, such as a mounted drive. A path for
  another operating system is simply not read.

The parts after the root are separated by `/`, and none is empty, `.` or
`..`.

The protected lists below hold the system folders that stay out of
reach whatever the operator approves, borrowed from Flatpak's reserved
paths and extended to macOS and Windows. A manifest naming one is
refused here; the host checks again on the resolved, symlink-free path,
with its own files directory and the operating system's real folders
added.

| Item | Kind | Summary |
| --- | --- | --- |
| [`HostPath`](#hostpath) | struct | A parsed `[capabilities.host_files]` path: a root and the parts under it. |
| [`HostPathRoot`](#hostpathroot) | enum | A named folder a host file path may start from. |
| [`protected_in`](#protected_in) | function | The `PROTECTED_HOME_PATHS` that `root` also reaches, as paths inside it. |
| [`PROTECTED_UNIX_PATHS`](#protected_unix_paths) | constant | System folders on Linux and macOS no plugin may read, or hold inside a folder it is given (Flatpak's reserved paths, plus macOS's own). |
| [`UNPROTECTED_UNIX_HOLES`](#unprotected_unix_holes) | constant | Folders inside `PROTECTED_UNIX_PATHS` that stay readable: removable media under `/run/media`, and the user data an immutable distribution (Fedora Silverblue, Kinoite and their kin) keeps under `/var`, where `/home`, `/mnt` and `/media` point. |
| [`PROTECTED_WINDOWS_PATHS`](#protected_windows_paths) | constant | Folders on a Windows drive no plugin may read, relative to the drive's root and compared without case. |
| [`PROTECTED_HOME_PATHS`](#protected_home_paths) | constant | Files and folders under the home folder no plugin may read: keys, keyrings and saved sign-ins of other programs, and browser profiles. |
| [`MAX_HOST_PATH_LEN`](#max_host_path_len) | constant | Longest path a `HostPath` may be written as, in bytes. |
| [`MAX_HOST_FILE_TARGET_LEN`](#max_host_file_target_len) | constant | Longest operator target for a host file path (see `HostPath::parse_target`), in bytes. |

## Structs

### HostPath

```rust
pub struct HostPath {
    pub root: HostPathRoot,
    pub parts: Vec<String>,
}
```

A parsed `[capabilities.host_files]` path: a root and the parts under it.

**Fields**

- `root`: Where the path starts.
- `parts`: The `/`-separated parts under the root; never empty for `~`, `/` and
  a drive, so a path never names a whole home or drive.

#### HostPath::parse

```rust
pub fn parse(text: &str) -> Option<Self>
```

Parses a path as a manifest writes it.

##### Arguments

* `text` - The path, such as `~/.aws` or `xdg-config/rclone`.

##### Returns

The path, or `None` when it is not one of the forms in the module
docs, is longer than [`MAX_HOST_PATH_LEN`](#max_host_path_len) bytes, or has a part that
is empty, `.`, `..`, or holds a backslash, colon or control
character.

#### HostPath::parse_target

```rust
pub fn parse_target(text: &str) -> Option<Self>
```

Parses where the operator points a requested host file instead (the
consent form's "Read from" field, typed or from the system's
picker): an absolute path on Linux and macOS (`/mnt/keys/aws`) or
on Windows (`D:\\keys\\aws` or `D:/keys/aws`).

##### Arguments

* `text` - The target, trimmed of surrounding whitespace.

##### Returns

The path, rooted at `/` or a drive, or `None` when it is empty, longer
than [`MAX_HOST_FILE_TARGET_LEN`](#max_host_file_target_len) bytes, not absolute, names a whole
root, or has a part that is empty, `.`, `..`, or holds a colon or
control character. Backslashes count as separators.

#### HostPath::is_protected

```rust
pub fn is_protected(&self) -> bool
```

Whether the path names, or sits inside, a folder on one of the
protected lists, judged on the text alone (the host judges the
resolved path again).

##### Returns

`true` when no host would read it.

Implements: `Clone`, `Debug`, `Eq`, `Hash`, `PartialEq`

## Enums

### HostPathRoot

```rust
pub enum HostPathRoot {
    Home,
    XdgConfig,
    XdgData,
    XdgCache,
    XdgDocuments,
    XdgDownload,
    XdgMusic,
    UnixRoot,
    Drive(char),
}
```

A named folder a host file path may start from.

**Variants**

- `Home`: `~`: the host user's home.
- `XdgConfig`: `xdg-config`: per-user configuration (`$XDG_CONFIG_HOME`,
  `~/Library/Application Support`, `%APPDATA%`).
- `XdgData`: `xdg-data`: per-user data (`$XDG_DATA_HOME`,
  `~/Library/Application Support`, `%APPDATA%`).
- `XdgCache`: `xdg-cache`: per-user caches (`$XDG_CACHE_HOME`, `~/Library/Caches`,
  `%LOCALAPPDATA%`).
- `XdgDocuments`: `xdg-documents`: the user's documents folder.
- `XdgDownload`: `xdg-download`: the user's downloads folder.
- `XdgMusic`: `xdg-music`: the user's music folder.
- `UnixRoot`: `/`: the root of the file system on Linux and macOS.
- `Drive`: `<letter>:/`: the root of one Windows drive, letter upper-cased.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

## Functions

### protected_in

```rust
pub fn protected_in(root: HostPathRoot) -> impl Iterator<Item = &'static str>
```

The [`PROTECTED_HOME_PATHS`](#protected_home_paths) that `root` also reaches, as paths inside it.

The user may have moved the folder elsewhere (`XDG_CONFIG_HOME`), and the
programs that keep keys there moved with it, so these are protected
wherever the folder is, not only at its usual place in the home folder.
The names of every operating system count, as they do for a `~/` path.

#### Arguments

* `root` - The folder a path starts from.

#### Returns

The `/`-separated paths, relative to `root`; none for a root that is not
a `xdg-config`, `xdg-data` or `xdg-cache` folder.

## Constants

### PROTECTED_UNIX_PATHS

```rust
pub const PROTECTED_UNIX_PATHS: &[&str] = _;
```

System folders on Linux and macOS no plugin may read, or hold inside a
folder it is given (Flatpak's reserved paths, plus macOS's own).

### UNPROTECTED_UNIX_HOLES

```rust
pub const UNPROTECTED_UNIX_HOLES: &[&str] = _;
```

Folders inside [`PROTECTED_UNIX_PATHS`](#protected_unix_paths) that stay readable: removable
media under `/run/media`, and the user data an immutable distribution
(Fedora Silverblue, Kinoite and their kin) keeps under `/var`, where
`/home`, `/mnt` and `/media` point.

### PROTECTED_WINDOWS_PATHS

```rust
pub const PROTECTED_WINDOWS_PATHS: &[&str] = _;
```

Folders on a Windows drive no plugin may read, relative to the drive's
root and compared without case.

### PROTECTED_HOME_PATHS

```rust
pub const PROTECTED_HOME_PATHS: &[&str] = _;
```

Files and folders under the home folder no plugin may read: keys,
keyrings and saved sign-ins of other programs, and browser profiles.

`.aws` stays off the list on purpose: the S3 destination asks for it,
and the operator approves it by name.

### MAX_HOST_PATH_LEN

```rust
pub const MAX_HOST_PATH_LEN: usize = 200;
```

Longest path a [`HostPath`](#hostpath) may be written as, in bytes.

### MAX_HOST_FILE_TARGET_LEN

```rust
pub const MAX_HOST_FILE_TARGET_LEN: usize = 1024;
```

Longest operator target for a host file path (see
[`HostPath::parse_target`](#hostpathparse_target)), in bytes.
