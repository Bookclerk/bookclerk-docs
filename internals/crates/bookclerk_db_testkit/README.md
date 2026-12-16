# bookclerk_db_testkit

Contract conformance test kit for code that talks to a Bookclerk database
plugin, below the library store.

Production hosts reach every database through an external adapter guest
that refuses interactive transactions and enforces the limits it
advertised. This kit holds the parts that need only the schema crate:

- [`BindingDatabase`]: a plugin-owned binding database whose batches go
  through an executor that applies the [`Profile`](../bookclerk_library_schema/test_support/README.md#profile)'s capability
  advertisement, as the `bookclerk-db-testkit` binary serves it to the
  TypeScript and Python SDKs.
- [`adapter`]: the conformance suite a database adapter plugin runs on an
  empty unit, in process or as its spawned guest, to prove it keeps the
  SQL-v1 contract the host relies on.
- [`fixtures`](fixtures.md) generates realistic rows near the caps, and [`paging`](../bookclerk_library_schema/test_support/paging.md)
  checks that a paged listing returns what the full listing returns.

An in-memory library store under a profile (`TestDatabase`) is in
`bookclerk-db-testkit-store`, which sits above `bookclerk-library`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`UnknownProfile`](#unknownprofile) | struct | A `BOOKCLERK_DB_TESTKIT_PROFILE` value that names no profile. |
| [`selected_profile`](#selected_profile) | function | The profile of the current `bookclerk-plugin test` run, or `Profile::Minimum` when the suite runs on its own. |
| [`PROFILE_ENV`](#profile_env) | constant | The environment variable `bookclerk-plugin test` sets to the profile of the current run. |

## Re-exports

- [`adapter::assert_adapter_conforms`](adapter.md#assert_adapter_conforms)
- [`adapter::run_adapter_suite`](adapter.md#run_adapter_suite)
- [`adapter::AdapterReport`](adapter.md#adapterreport)
- [`binding::BindingDatabase`](binding.md#bindingdatabase)
- [`bookclerk_library_schema::test_support::paging`](../bookclerk_library_schema/test_support/paging.md)
- [`bookclerk_library_schema::test_support::uncapped`](../bookclerk_library_schema/test_support/README.md#uncapped)
- [`bookclerk_library_schema::test_support::Profile`](../bookclerk_library_schema/test_support/README.md#profile)
- [`bookclerk_library_schema::test_support::ReadTally`](../bookclerk_db_exec/begin_gate.md#readtally)
- [`bookclerk_library_schema::test_support::INTERACTIVE_TRANSACTIONS_REFUSED`](../bookclerk_db_exec/begin_gate.md#interactive_transactions_refused)

## Modules

- [`adapter`](adapter.md): Conformance suite for database adapter plugins.
- [`binding`](binding.md): A plugin-owned database that behaves like a granted `[[databases]]` binding on a deployed host.
- [`fixtures`](fixtures.md): Realistic row contents sized against a capability advertisement.

## Structs

### UnknownProfile

```rust
pub struct UnknownProfile(pub String);
```

A `BOOKCLERK_DB_TESTKIT_PROFILE` value that names no profile.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Functions

### selected_profile

```rust
pub fn selected_profile() -> Result<Profile, UnknownProfile>
```

The profile of the current `bookclerk-plugin test` run, or
[`Profile::Minimum`](../bookclerk_library_schema/test_support/README.md#profile) when the suite runs on its own.

A Rust suite opens its `TestDatabase` (from `bookclerk-db-testkit-store`) or [`BindingDatabase`](binding.md#bindingdatabase) under
this profile so each of the command's runs exercises a different
advertisement, as the TypeScript and Python kits do by default.

#### Errors

Returns [`UnknownProfile`](#unknownprofile) when the variable is set to a name outside
`Profile::ALL`.

## Constants

### PROFILE_ENV

```rust
pub const PROFILE_ENV: &str = "BOOKCLERK_DB_TESTKIT_PROFILE";
```

The environment variable `bookclerk-plugin test` sets to the profile of
the current run.
