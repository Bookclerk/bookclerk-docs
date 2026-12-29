# bookclerk_dev::notices

The license files every Bookclerk package carries (`cargo package-notices`):
the project's `LICENSE` and `TRADEMARK.md`, and `THIRD-PARTY-NOTICES.txt`,
which names the third-party software in the package with its license texts.
The same list goes into `sbom`'s `SBOM.cdx.json`, for programs.

The crates come from Cargo's own dependency graph, for the packages and
features the build used, and their texts from the crates' sources. The npm
packages in the web app come from its build
(`WEB_LICENSES`), and those in a plugin from the plugin's build
(`PLUGIN_LICENSES`). What no lockfile names is listed by hand in
`packaging/notices/components.toml`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Contents`](#contents) | struct | The crates one package is built from. |
| [`write_license_files`](#write_license_files) | function | Writes the license files of a package built from `contents` for this computer's target into `dir`, replacing earlier ones. |
| [`write_plugin_license_files`](#write_plugin_license_files) | function | Writes the license files of one plugin's archive into `dir`, replacing earlier ones: the notices list the crates or npm packages of that plugin only. |
| [`require_license_files`](#require_license_files) | function | Checks that `dir` holds the license files every package carries, and its software bill of materials. |
| [`check_notices`](#check_notices) | function | Checks, without building anything, that the notices of every package can be written for every target Bookclerk ships: each crate and component has a license text, and no hand-kept component is left over. The packages include each plugin's archive (`cargo package-plugins`). Checks too that no program links FDK AAC with GPL code that has no exception for it. |

## Structs

### Contents

```rust
pub struct Contents {
    pub packages: Vec<String>,
    pub features: Vec<String>,
}
```

The crates one package is built from.

**Fields**

- `packages`: Cargo packages the build selected with `-p`.
- `features`: Cargo features it turned on, as `package/feature`.

#### Contents::platform

```rust
pub fn platform(root: &Path, extra: &[String]) -> Result<Self>
```

What `cargo package-platform` builds, and `extra` packages with it.

##### Arguments

* `root` - Cargo workspace root directory.
* `extra` - More Cargo packages, such as the demo's storefronts.

##### Errors

Returns an error when the workspace's packages can't be read.

#### Contents::desktop

```rust
pub fn desktop(root: &Path) -> Result<Self>
```

What `cargo package-desktop` builds: the platform and the window.

##### Arguments

* `root` - Cargo workspace root directory.

##### Errors

Returns an error when the workspace's packages can't be read.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Functions

### write_license_files

```rust
pub fn write_license_files(
    root: &Path,
    dir: &Path,
    contents: &Contents,
    version: &str,
) -> Result<()>
```

Writes the license files of a package built from `contents` for this
computer's target into `dir`, replacing earlier ones.

#### Arguments

* `root` - Cargo workspace root directory, with the web app built.
* `dir` - The package's folder; created when missing.
* `contents` - What the package was built from.
* `version` - The package's version, named in the notices.

#### Errors

Returns an error when Cargo fails, a component has no license text, the
web app wasn't built, `dir` is `root` itself, or a file can't be written.

### write_plugin_license_files

```rust
pub fn write_plugin_license_files(
    root: &Path,
    dir: &Path,
    guest: &DiscoveredGuest,
    version: &str,
) -> Result<()>
```

Writes the license files of one plugin's archive into `dir`, replacing
earlier ones: the notices list the crates or npm packages of that plugin
only.

#### Arguments

* `root` - Cargo workspace root directory.
* `dir` - The plugin's staged folder.
* `guest` - The plugin.
* `version` - The package's version, named in the notices.

#### Errors

As [`write_license_files`](#write_license_files), and when the plugin's list of npm packages
is missing or out of date.

### require_license_files

```rust
pub fn require_license_files(dir: &Path) -> Result<()>
```

Checks that `dir` holds the license files every package carries, and its
software bill of materials.

#### Arguments

* `dir` - A package's folder, staged or installed.

#### Errors

Returns an error naming the first file that is missing or empty, or
notices or a bill of materials this tool didn't write.

### check_notices

```rust
pub fn check_notices(root: &Path) -> Result<()>
```

Checks, without building anything, that the notices of every package can
be written for every target Bookclerk ships: each crate and component has
a license text, and no hand-kept component is left over. The packages
include each plugin's archive (`cargo package-plugins`). Checks too that
no program links FDK AAC with GPL code that has no exception for it.

The web app's npm packages are checked only once it is built.

#### Arguments

* `root` - Cargo workspace root directory.

#### Errors

Returns an error naming what has no license text, a component no package
contains, or a program that mixes FDK AAC with code under the GPL alone.
