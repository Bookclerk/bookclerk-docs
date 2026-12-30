# bookclerk_plugin_abi_wire

Generated Cap'n Proto code and wire DTO codecs of the Bookclerk plugin
ABI.

This crate holds the code that changes only when
`bookclerk-plugin-abi/schema/*.capnp` changes: the `capnpc` output
([`plugin_capnp`](plugin_capnp/README.md), and `plugin_host_capnp` with feature `host`), the
[`generated`](generated.md) DTOs and codecs that `scripts/gen-plugin-abi.py` writes, and
the few hand-written types and helpers those codecs name ([`error`](error.md),
[`json_bytes`](json_bytes/README.md), [`extensible_config`](extensible_config.md), [`genre_labels`](genre_labels.md) and the codec
helpers in `rpc`). Keeping it apart lets an edit to a hand-written ABI
type recompile without recompiling about 210k lines of generated code.

The schemas themselves live in `crates/bookclerk-plugin-abi/schema/`,
where the SDK generators, docs and CI look for them; `build.rs` reads
them from there.

Depend on `bookclerk-plugin-abi` instead of this crate: it re-exports
every module here at the same path. This crate depends on no other
Bookclerk crate.

## Re-exports

- [`account_permission::AccountPermission`](account_permission.md#accountpermission)
- [`account_permission::PermissionKey`](account_permission.md#permissionkey)
- [`account_permission::ServiceName`](account_permission.md#servicename)
- [`error::LimitExceeded`](error.md#limitexceeded)
- [`error::PluginError`](error.md#pluginerror)
- [`error::PluginErrorCode`](error.md#pluginerrorcode)
- [`error::Result`](error.md#result)
- [`error::ACCOUNT_PERMISSION_NEEDED`](error.md#account_permission_needed)
- [`error::REFRESH_KEPT_ELSEWHERE`](error.md#refresh_kept_elsewhere)
- [`extensible_config::ExtensibleConfig`](extensible_config.md#extensibleconfig)
- [`extensible_config::JSON_MEDIA_TYPE`](extensible_config.md#json_media_type)

## Modules

- [`account_permission`](account_permission.md): An account owner's permission for one outside service (`docs/plugins/abi.md#account-permissions`).
- [`error`](error.md): Plugin error model shared by host and guests.
- [`extensible_config`](extensible_config.md): `ExtensibleConfig`: versioned plugin-specific config.
- [`generated`](generated.md): GENERATED FILE - do not edit. Run `python3 scripts/gen-plugin-abi.py --write` after changing crates/bookclerk-plugin-abi/schema/plugin.capnp.
- [`genre_labels`](genre_labels.md): Helpers for genre label paths: building them in plugins, bounding them at the host boundary, and the interim flat text the library stores.
- [`json_bytes`](json_bytes/README.md): Serde helpers projecting Cap'n Proto `Data` fields as base64 text in JSON.
- [`plugin_capnp`](plugin_capnp/README.md): Generated Cap'n Proto RPC interfaces (`schema/plugin.capnp`).
- [`plugin_host_capnp`](plugin_host_capnp/README.md): Host-private Cap'n Proto RPC interfaces (`schema/plugin_host.capnp`).
