# bookclerk_library

Canonical Bookclerk library database.

`LibraryStore` is SeaORM-backed: every backend is a
[`sea_orm::DatabaseConnection`](https://docs.rs/sea_orm/latest/sea_orm/database/db_connection/struct.DatabaseConnection.html). Engine connect/migrate/proxy quirks live in
the database plugin (`bookclerk-plugin-database-sqlite` (and the optional postgres guest)); hosts open the store via
the external guest RPC. This crate owns the greenfield schema
([`migrations`](migrations.md)), typed [`entities`](entities/README.md), and the store API. See
`docs/server/database.md`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AtomicTxnBackend`](#atomictxnbackend) | trait | Backend that runs `crate::LibraryStore` named security operations as a single guest atomic batch. |
| [`TypedAtomicExec`](#typedatomicexec) | trait | Runs a host-authorized typed `bookclerk_plugin_abi::ExecuteRequest` as one guest `executeAtomic`. |
| [`AdapterUnitHandles`](#adapterunithandles) | trait | Opens adapter-held unit handles for one logical database unit. |
| [`UnitHandleControl`](#unithandlecontrol) | trait | Commits or releases one open handle. |
| [`UnitRebind`](#unitrebind) | trait | Repoints one logical database at a new adapter unit after a staged restore committed into it (`replacesInPlace = false`), for example a new database. The host implements it: config for the library unit, the plugin database registry for a binding. |
| [`NamedAtomicRunner`](#namedatomicrunner) | trait | Runs one compiled named plan as a single atomic batch. |
| [`DbAtomicResult`](#dbatomicresult) | struct | Host-interpreted result of a named atomic operation. |
| [`LosingCopy`](#losingcopy) | struct | The stored copy a release sets aside: the copy at `destination` as it was read, identified by its `write_id`. |
| [`BackendMigrateOptions`](#backendmigrateoptions) | struct | Options for a backend-to-backend library copy. |
| [`BackendMigrateSummary`](#backendmigratesummary) | struct | Per-table row counts copied (or that would be copied in dry-run mode). |
| [`BackupRepository`](#backuprepository) | struct | On-disk backup repository rooted at `files_dir/backups`. |
| [`BackupListEntry`](#backuplistentry) | struct | Catalog entry used by `bookclerk db backup list`. |
| [`BackupManifest`](#backupmanifest) | struct | On-disk recovery-point metadata (`manifests/<id>.json`). |
| [`BackupOutcome`](#backupoutcome) | struct | Result of publishing a recovery point. |
| [`BackupRequest`](#backuprequest) | struct | Inputs for an automatic or CLI backup. |
| [`BackupUnit`](#backupunit) | struct | One logical database in a recovery point (library or plugin binding). |
| [`CanonicalDatabaseSchema`](#canonicaldatabaseschema) | struct | Admitted canonical schema used to export or restore one database unit. |
| [`CanonicalExportOpts`](#canonicalexportopts) | struct | Options for a consistent canonical export. |
| [`CanonicalRestoreOpts`](#canonicalrestoreopts) | struct | Negotiated limits for parameterized canonical restore. |
| [`CanonicalTableSchema`](#canonicaltableschema) | struct | One admitted `CREATE TABLE` plus its parsed IR. |
| [`IdentityHighWater`](#identityhighwater) | struct | Identity high-water for one generated column. |
| [`PreparedPluginUnit`](#preparedpluginunit) | struct | Open plugin binding captured through the active adapter session. |
| [`RestorePlan`](#restoreplan) | struct | Library restore result plus plugin units for the host to apply. |
| [`SchemaBackupOpts`](#schemabackupopts) | struct | Optional in-place backup taken before applying ups or downs. |
| [`UnitHandle`](#unithandle) | struct | One open read view or staged unit. |
| [`ValidatedBackup`](#validatedbackup) | struct | Recovery point whose objects, schema, and typed rows have been verified. |
| [`ConsumeCallId`](#consumecallid) | struct | One request's identity for a consume-once op, reused by every retry of that request and never shared between requests. |
| [`InProcessSqlite`](#inprocesssqlite) | struct | Runs compiled named plans on a local SeaORM SQLite connection. |
| [`PluginMigrationHistory`](#pluginmigrationhistory) | struct | Ordered durable plugin migration history. |
| [`PluginMigrationSequence`](#pluginmigrationsequence) | struct | Proven, ordered plugin migration sequence. |
| [`ProvenPluginMigration`](#provenpluginmigration) | struct | One proven registered migration. |
| [`NamedAtomicBackend`](#namedatomicbackend) | struct | An `AtomicTxnBackend` that compiles every named operation and hands the plan to a `NamedAtomicRunner`. |
| [`SchemaWalk`](#schemawalk) | struct | Result of walking a host migration plan from one version to another. |
| [`SessionClientInfo`](#sessionclientinfo) | struct | Parsed client presentation for a session row. |
| [`GuestReadRelay`](#guestreadrelay) | struct | Checks a read-only wrapped batch's frames and turns them into the guest's frames (sans-IO: fed one decoded frame at a time). |
| [`AcquireWriteGuard`](#acquirewriteguard) | enum | Which edition state a `DbAtomicParams::SetAcquireStatus` write may replace, decided by the batch itself. |
| [`DbAtomicParams`](#dbatomicparams) | enum | Named atomic library operation compiled by the host into a generic plan. |
| [`CanonicalObject`](#canonicalobject) | enum | One immutable canonical object (hashed before compression). |
| [`BackupReason`](#backupreason) | enum | Why a backup was written. |
| [`BackupResolve`](#backupresolve) | enum | How `resolve_backup_spec` located a recovery point. |
| [`CanonicalRestoreKind`](#canonicalrestorekind) | enum | How restore applies DDL companions. |
| [`DatabaseUnitKind`](#databaseunitkind) | enum | Logical kind of one database unit in a recovery point. |
| [`RelayedFrame`](#relayedframe) | enum | One frame for the guest, after `GuestReadRelay::push` checked it. |
| [`migrate_library_backend`](#migrate_library_backend) | function | Preview a copy between the supplied stores. |
| [`preview_backend_migration`](#preview_backend_migration) | function | Counts the rows a backend copy would read, without opening the destination. |
| [`restore_backup_unit`](#restore_backup_unit) | function | Destructively replaces one logical database with `unit`. Never merges. |
| [`library_ddl_for_schema_state`](#library_ddl_for_schema_state) | function | Library DDL that matches `state`, not necessarily this binary's latest pack. |
| [`sort_tables_by_foreign_keys`](#sort_tables_by_foreign_keys) | function | FK-safe table order (parents before children). Cycles fail closed. |
| [`verify_recovery_point`](#verify_recovery_point) | function | Parses the manifest, rejects unsupported formats, and verifies every referenced object **before** the caller starts a destructive restore. |
| [`admit_canonical_schema`](#admit_canonical_schema) | function | Parses and fully admits a diagnostic/imported canonical SQL script. |
| [`admit_canonical_statements`](#admit_canonical_statements) | function | Admits already-separated canonical `CREATE TABLE` / `CREATE INDEX` statements. |
| [`apply_admitted_sql`](#apply_admitted_sql) | function | Applies admitted canonical DDL plus binding companions (tests / bootstrap). |
| [`archive_backup`](#archive_backup) | function | Packages one recovery point (manifest + referenced objects) as `.tar.gz`. |
| [`backup_library`](#backup_library) | function | Writes a crash-safe recovery point under `files_dir/backups/`. |
| [`extract_backup_archive`](#extract_backup_archive) | function | Extracts a `.tar.gz` recovery-point archive into `dest` (a backups root). |
| [`filter_library_pack_ddl`](#filter_library_pack_ddl) | function | Library migration packs may include seed `INSERT`s. Those are table data (captured from rows), not schema objects. This keeps admitted `CREATE TABLE` / `CREATE INDEX` and skips seed DML. Any other statement fails closed. |
| [`library_canonical_schema`](#library_canonical_schema) | function | Admitted library schema for this binary's current pack (frozen ups + unreleased). |
| [`library_canonical_schema_for_state`](#library_canonical_schema_for_state) | function | Admitted library schema for `state`. |
| [`list_backups`](#list_backups) | function | Lists published recovery points oldest-first. |
| [`plugin_canonical_schema_from_ddl_catalog`](#plugin_canonical_schema_from_ddl_catalog) | function | Rebuilds plugin schema from durable `bookclerk_sql_ddl` on an open connection. |
| [`prune_automatic_backups`](#prune_automatic_backups) | function | Deletes oldest automatic pre-migrate recovery points. Never deletes `manual`. |
| [`resolve_backup_spec`](#resolve_backup_spec) | function | Resolves a recovery-point id, timestamp prefix, or archive path. |
| [`restore_backup`](#restore_backup) | function | Restores the library unit after verifying **all** objects and units. |
| [`restore_backup_in_repo`](#restore_backup_in_repo) | function | Restores from an already-open repository (extracted archives). |
| [`apply_binding_bootstrap`](#apply_binding_bootstrap) | function | Applies host-owned binding bootstrap when the binding is uninitialized. |
| [`binding_bootstrap_plan`](#binding_bootstrap_plan) | function | Statements to apply for `state`, or `None` when the binding already matches. |
| [`db_atomic_operation_id`](#db_atomic_operation_id) | function | Caller-owned idempotency key for an atomic attempt. |
| [`db_atomic_request_hash`](#db_atomic_request_hash) | function | SHA-256 hex digest of the idempotency-relevant fields of `op`. |
| [`db_consume_operation_id`](#db_consume_operation_id) | function | Idempotency key of a consume-once op (`takeOidcRpState`, `takeWebauthnChallenge`) for one request. |
| [`execute_db_atomic`](#execute_db_atomic) | function | Runs a compiled named atomic as one native SQL transaction. |
| [`execute_named_atomic`](#execute_named_atomic) | function | Compiles `params` and runs the plan as one native SQL transaction. |
| [`apply_plugin_migrations`](#apply_plugin_migrations) | function | Applies the pending registered suffix. Idempotent when history already matches. |
| [`history_from_execute_reply`](#history_from_execute_reply) | function | Parses journal rows from a typed select reply. |
| [`load_plugin_migration_history`](#load_plugin_migration_history) | function | Reads the host-private plugin migration journal. |
| [`next_pending_plugin_migration`](#next_pending_plugin_migration) | function | Next registered migration after a verified durable prefix, if any. |
| [`plugin_apply_statements`](#plugin_apply_statements) | function | One atomic apply unit: serialization slot, registered ops, host journal append. |
| [`plugin_binding_type_env`](#plugin_binding_type_env) | function | Binding catalog after host bootstrap plus schema ops from the first `applied` registered migrations. |
| [`plugin_history_session_matches`](#plugin_history_session_matches) | function | True when a binding session's captured history digest still matches durable history. |
| [`plugin_journal_has_entry`](#plugin_journal_has_entry) | function | True when `history` already contains this `(ordinal, id, checksum)` row. |
| [`plugin_journal_select_request`](#plugin_journal_select_request) | function | Typed SELECT used by RPC hosts to read the plugin migration journal. |
| [`prove_plugin_migration_sequence`](#prove_plugin_migration_sequence) | function | Proves a complete registration with one evolving `SqlTypeEnv`. |
| [`require_history_prefix`](#require_history_prefix) | function | Fail closed unless durable history is an exact prefix of `registered`. |
| [`sql_string_literal`](#sql_string_literal) | function | SQL string literal with `'` doubled. |
| [`plan_schema_walk`](#plan_schema_walk) | function | Plans ups or downs from `from` toward `to` using `plan`. |
| [`plan_schema_walk_from_state`](#plan_schema_walk_from_state) | function | Plans a frozen walk from an explicit `SchemaState`. |
| [`classify_session_client`](#classify_session_client) | function | Classify a User-Agent (or missing UA for API/bearer clients). |
| [`check_guest_read_reply`](#check_guest_read_reply) | function | What the inline path makes of a whole `reply` to `wrapped`, the receipt-wrapped form of the read `guest`: validated against the wrapped request and `caps`, then unwrapped to the guest's statements. A `GuestReadRelay` fed the same reply's frames agrees with it. |
| [`compile_claim_event_delivery`](#compile_claim_event_delivery) | function | Compiles a host-side CAS claim for one pending `event_deliveries` row. |
| [`compile_named_request`](#compile_named_request) | function | Compiles a named atomic request into canonical Bookclerk SQL. |
| [`execute_guest_streamed_with`](#execute_guest_streamed_with) | function | Answers a guest's `executeStreamed`: authorizes and wraps `req` as `super::execute_guest_atomic_with` does, opens the adapter's stream with `open`, and relays a read as it arrives. |
| [`expired_receipt_prune`](#expired_receipt_prune) | function | One bounded receipt-expiry statement: removes up to `limit` receipts whose replay window closed before `now`, oldest first. |
| [`interpret_typed_exec`](#interpret_typed_exec) | function | Maps a typed `ExecuteReply` onto a host `DbAtomicResult`. |
| [`validate_execute_reply`](#validate_execute_reply) | function | Rejects a guest `ExecuteReply` that does not echo the sent request or exceeds negotiated caps. |
| [`validate_streamed_execute_reply`](#validate_streamed_execute_reply) | function | `validate_execute_reply` for a reply reassembled from `executeStreamed` frames. |
| [`apply_merged_sources`](#apply_merged_sources) | function | Apply merged bib / editions / hints onto a wishlist row from its source snapshots. |
| [`pick_better_description`](#pick_better_description) | function | Prefer HTML blurbs over plain text; otherwise the longer string wins. |
| [`SharedAdapterUnitHandles`](#sharedadapterunithandles) | type alias | Shared handle stored on backup and restore options. |
| [`SharedUnitRebind`](#sharedunitrebind) | type alias | Shared rebind stored on unit handles. |
| [`InProcessSqliteAtomic`](#inprocesssqliteatomic) | type alias | The `crate::AtomicTxnBackend` over a local SQLite connection. |
| [`LEFT_BEHIND_TABLES`](#left_behind_tables) | constant | Tables the copy leaves behind on purpose, each with the reason. |
| [`MIGRATION_REQUIRES_EXCLUSIVITY`](#migration_requires_exclusivity) | constant | Explains why a data-copy request cannot safely start on today's adapters. |
| [`CHUNK_TARGET_UNCOMPRESSED_BYTES`](#chunk_target_uncompressed_bytes) | constant | Target uncompressed JSON size for one table-data chunk. |
| [`BACKUPS_DIR`](#backups_dir) | constant | Subdirectory of `$BOOKCLERK_FILES_DIR` holding the backup repository. |
| [`BACKUP_FORMAT_VERSION`](#backup_format_version) | constant | Manifest format written by this binary. |
| [`BACKUP_RETENTION`](#backup_retention) | constant | Automatic `pre-migrate` recovery points retained after prune. |
| [`LIBRARY_SKIP_TABLES`](#library_skip_tables) | constant | Library registry rows are environment-local (`unit_ref` is not portable). |
| [`BOOKCLERK_SCHEMA_NAMESPACE`](#bookclerk_schema_namespace) | constant | Ledger namespace for host library schema and Bookclerk-owned binding bootstrap. |
| [`MAX_PLUGIN_MIGRATION_APPLY_ATTEMPTS`](#max_plugin_migration_apply_attempts) | constant | Bounded retries for **one** expected plugin migration apply unit. |
| [`RECEIPT_PRUNE_BATCH`](#receipt_prune_batch) | constant | Most receipts one `expired_receipt_prune` statement removes. |
| [`RECEIPT_REPLAY_HOURS`](#receipt_replay_hours) | constant | How long a receipt answers replays after it commits. |

## Re-exports

- [`bookclerk_secrets::database_credential`](../bookclerk_secrets/database_credential.md)
- [`bookclerk_secrets::master_key`](../bookclerk_secrets/master_key.md)
- [`bookclerk_secrets::master_key_recovery`](../bookclerk_secrets/master_key_recovery.md)
- [`bookclerk_secrets::password`](../bookclerk_secrets/password.md)
- [`bookclerk_secrets::recovery_code`](../bookclerk_secrets/recovery_code.md)
- [`bookclerk_keystore::CREDENTIAL_NAME` as `SYSTEMD_CREDENTIAL_NAME`](../bookclerk_keystore/README.md#credential_name)
- [`bookclerk_plugin_abi::AdapterBackupOps`](../bookclerk_plugin_abi/backup_ops.md#adapterbackupops)
- [`bookclerk_plugin_abi::GuestSqlPolicy`](../bookclerk_plugin_abi_sql/guest_sql.md#guestsqlpolicy)
- [`bookclerk_plugin_abi::SharedAdapterBackupOps`](../bookclerk_plugin_abi/backup_ops.md#sharedadapterbackupops)
- [`bookclerk_resolve::Abridgement`](../bookclerk_resolve/kinds.md#abridgement)
- [`bookclerk_resolve::Entitlement`](../bookclerk_resolve/kinds.md#entitlement)
- [`bookclerk_resolve::ExpressionKind`](../bookclerk_resolve/kinds.md#expressionkind)
- [`bookclerk_resolve::HoldingAccess`](../bookclerk_resolve/kinds.md#holdingaccess)
- [`bookclerk_resolve::IdentifierScheme`](../bookclerk_resolve/kinds.md#identifierscheme)
- [`bookclerk_resolve::MediaKind`](../bookclerk_resolve/kinds.md#mediakind)
- [`bookclerk_resolve::WorkKind`](../bookclerk_resolve/kinds.md#workkind)
- [`bookclerk_secrets::KeyError`](../bookclerk_secrets/error.md#keyerror)
- [`bookclerk_storefront::text::decode_html_entities`](../bookclerk_storefront/text.md#decode_html_entities)
- [`bookclerk_storefront::text::decode_html_entities_cow`](../bookclerk_storefront/text.md#decode_html_entities_cow)
- [`bookclerk_storefront::text::decode_html_entities_in_place`](../bookclerk_storefront/text.md#decode_html_entities_in_place)
- [`bookclerk_storefront::text::decode_html_entities_opt`](../bookclerk_storefront/text.md#decode_html_entities_opt)
- [`bookclerk_storefront::text::decode_html_entities_opt_in_place`](../bookclerk_storefront/text.md#decode_html_entities_opt_in_place)
- [`bookclerk_storefront::text::str_maybe_html_entity`](../bookclerk_storefront/text.md#str_maybe_html_entity)
- [`email::gravatar_hash`](email.md#gravatar_hash)
- `error::EntityKind`
- `error::LibraryError`
- `error::Missing`
- `error::Result`
- `host_schema::apply_host_schema`
- `host_schema::apply_host_schema_with_batch`
- `host_schema::apply_host_schema_with_batch_opts`
- `host_schema::apply_host_schema_with_options`
- `host_schema::current_schema_state`
- `host_schema::current_schema_state_in`
- `host_schema::current_schema_version`
- `host_schema::ensure_restore_target_is_replaceable`
- `host_schema::migrate_host_schema_to`
- `host_schema::migrate_host_schema_to_with_batch`
- `host_schema::require_schema_migrations`
- `host_schema::schema_state_compatible`
- `host_schema::SchemaApplyOptions`
- `host_schema::SchemaBatch`
- `host_schema::MIGRATION_LEASE_TTL`
- `host_schema::MIGRATION_LEASE_WAIT`
- [`master_key::configure_master_key`](../bookclerk_secrets/master_key.md#configure_master_key)
- [`master_key::configure_master_key_with`](../bookclerk_secrets/master_key.md#configure_master_key_with)
- [`master_key::discard_minted_master_key`](../bookclerk_secrets/master_key.md#discard_minted_master_key)
- [`master_key::encode_master_key_file`](../bookclerk_secrets/master_key.md#encode_master_key_file)
- [`master_key::export_master_key`](../bookclerk_secrets/master_key.md#export_master_key)
- [`master_key::import_master_key`](../bookclerk_secrets/master_key.md#import_master_key)
- [`master_key::inspect_master_key`](../bookclerk_secrets/master_key.md#inspect_master_key)
- [`master_key::install_master_key`](../bookclerk_secrets/master_key.md#install_master_key)
- [`master_key::key_store_preference`](../bookclerk_secrets/master_key.md#key_store_preference)
- [`master_key::master_key_envelope`](../bookclerk_secrets/master_key.md#master_key_envelope)
- [`master_key::master_key_fingerprint`](../bookclerk_secrets/master_key.md#master_key_fingerprint)
- [`master_key::master_key_is_wrapped`](../bookclerk_secrets/master_key.md#master_key_is_wrapped)
- [`master_key::master_key_path`](../bookclerk_secrets/master_key.md#master_key_path)
- [`master_key::move_master_key`](../bookclerk_secrets/master_key.md#move_master_key)
- [`master_key::prepare_master_key_dir`](../bookclerk_secrets/master_key.md#prepare_master_key_dir)
- [`master_key::require_master_key`](../bookclerk_secrets/master_key.md#require_master_key)
- [`master_key::resolve_master_key_detailed`](../bookclerk_secrets/master_key.md#resolve_master_key_detailed)
- [`master_key::set_key_store_preference`](../bookclerk_secrets/master_key.md#set_key_store_preference)
- [`master_key::set_keychain_vault`](../bookclerk_secrets/master_key.md#set_keychain_vault)
- [`master_key::set_systemd_creds_vault`](../bookclerk_secrets/master_key.md#set_systemd_creds_vault)
- [`master_key::store_master_key`](../bookclerk_secrets/master_key.md#store_master_key)
- [`master_key::uncache_master_key`](../bookclerk_secrets/master_key.md#uncache_master_key)
- [`master_key::warn_unwrapped_master_key`](../bookclerk_secrets/master_key.md#warn_unwrapped_master_key)
- [`master_key::wrap_master_key`](../bookclerk_secrets/master_key.md#wrap_master_key)
- [`master_key::KeyStorePreference`](../bookclerk_secrets/master_key.md#keystorepreference)
- [`master_key::MasterKey`](../bookclerk_secrets/master_key.md#masterkey)
- [`master_key::MasterKeyFormat`](../bookclerk_secrets/master_key.md#masterkeyformat)
- [`master_key::MasterKeyResolution`](../bookclerk_secrets/master_key.md#masterkeyresolution)
- [`master_key::StoredMasterKey`](../bookclerk_secrets/master_key.md#storedmasterkey)
- [`master_key::SystemdCredsFactory`](../bookclerk_secrets/master_key.md#systemdcredsfactory)
- [`master_key::AUTH_PASSWORD_ENV` as `MASTER_KEY_AUTH_PASSWORD_ENV`](../bookclerk_secrets/master_key.md#auth_password_env)
- [`master_key_recovery::record_recovery_copy`](../bookclerk_secrets/master_key_recovery.md#record_recovery_copy)
- [`master_key_recovery::recovery_copy_state`](../bookclerk_secrets/master_key_recovery.md#recovery_copy_state)
- [`master_key_recovery::recovery_record_path`](../bookclerk_secrets/master_key_recovery.md#recovery_record_path)
- [`master_key_recovery::RecoveryCopyChoice`](../bookclerk_secrets/master_key_recovery.md#recoverycopychoice)
- [`master_key_recovery::RecoveryCopyState`](../bookclerk_secrets/master_key_recovery.md#recoverycopystate)
- [`migrations::binding_bootstrap_type_env`](migrations.md#binding_bootstrap_type_env)
- [`migrations::host_migration_plan`](migrations.md#host_migration_plan)
- [`migrations::min_supported_schema_version`](migrations.md#min_supported_schema_version)
- [`migrations::LIBRARY_LEASES_DDL`](migrations.md#library_leases_ddl)
- [`migrations::SCHEMA_MIGRATIONS_DDL`](migrations.md#schema_migrations_ddl)
- [`migrations::SCHEMA_VERSION`](migrations.md#schema_version)
- `models::branch_request_dedup_key`
- `models::catalog_subscribers_for_event`
- `models::collapse_live_subscriber_nodes`
- `models::content_kind_from_classic`
- `models::content_kind_to_classic`
- `models::event_filter_matches`
- `models::event_matches_wake_grants`
- `models::intersect_event_filters`
- `models::is_downloadable`
- [`models::is_episode`](../bookclerk_storefront/content_kind.md#is_episode)
- [`models::is_podcast_parent`](../bookclerk_storefront/content_kind.md#is_podcast_parent)
- `models::is_valid_queue_name`
- `models::job_backoff_run_after`
- `models::normalize_theme`
- `models::plugin_scheduled_dedup_key`
- `models::portal_prefs_key`
- `models::push_queue_wisher`
- `models::queue_entry_key`
- `models::queue_name_or_bus`
- `models::subscription_matches_event`
- `models::user_prefs_key`
- `models::wake_grants_from_subscriptions`
- `models::AccountLinkRecord`
- `models::AccountRecord`
- `models::AcquireStatus`
- `models::AcquireStatusCounts`
- `models::BranchRequestTarget`
- `models::ClaimTicketRecord`
- `models::DomainEventRecord`
- `models::EmbeddingRecord`
- `models::EnqueueJobSpec`
- `models::EnqueueOutcome`
- `models::EventCatalogSubscription`
- `models::EventDeliveryFence`
- `models::EventDeliveryMetrics`
- `models::EventDeliveryRecord`
- `models::EventStreamPage`
- `models::EventStreamRead`
- `models::EventStreamStart`
- `models::EventSubscriber`
- `models::EventSubscriberCatalogRecord`
- `models::EventSubscriberNodeRecord`
- `models::EventWakeGrant`
- `models::GlobalQueueEntry`
- `models::JobClaimCursor`
- `models::JobClaimPage`
- `models::JobFence`
- `models::JobKind`
- `models::JobPayload`
- `models::JobRecord`
- `models::JobResourceClass`
- `models::JobState`
- `models::JobTempPath`
- `models::JobTrigger`
- `models::ListeningProgressRecord`
- `models::OidcClientRecord`
- `models::OperatorSessionRecord`
- `models::PendingWakeProgress`
- `models::PortalIdentity`
- `models::PortalSessionKind`
- `models::PortalSessionRecord`
- `models::PublishDomainEventOutcome`
- `models::PublishDomainEventSpec`
- `models::QueueWisher`
- `models::RequestStatus`
- `models::SecurityAuditEvent`
- `models::StoredPasskey`
- `models::StorefrontAllowance`
- `models::TasteChart`
- `models::TasteHolder`
- `models::TasteTitle`
- `models::TitleRequestRecord`
- `models::TitleRequestSourceRecord`
- `models::UserIntegrationHint`
- `models::UserInviteRecord`
- `models::UserListeningHint`
- `models::UserPreferences`
- `models::UserPresenceExtras`
- `models::UserRecord`
- `models::UserRole`
- `models::UserSsoPicture`
- `models::UserStatus`
- `models::UserTitleState`
- `models::WishlistPurchaseHint`
- `models::WishlistStoreEdition`
- `models::WorkRecord`
- `models::CORE_EVENTS_QUEUE`
- `models::EDITION_ACQUIRE_CHANGED`
- `models::EVENT_DELIVERY_DEFAULT_RETENTION_SECS`
- `models::EVENT_DELIVERY_MAX_ATTEMPTS`
- `models::EVENT_RESOURCE_CLASS_NETWORK`
- `models::EVENT_SUBSCRIBER_HEARTBEAT_TTL_SECS`
- `models::FOLLOW_CHANGED`
- `models::HOST_CONSUMER_PREFIX`
- `models::INGEST_BATCH_FINISHED`
- `models::JOB_PAYLOAD_VERSION`
- `models::LISTENING_SYNCED`
- `models::MAX_QUEUE_NAME_LEN`
- `models::MAX_QUEUE_WISHERS`
- `models::NODE_QUEUE_PREFIX`
- `models::OPERATOR_PREFS_KEY`
- `models::QUEUE_CONTENT_TYPE_BYTES`
- `models::QUEUE_CONTENT_TYPE_JSON`
- `models::QUEUE_CONTENT_TYPE_TEXT`
- `models::WISHLIST_CHANGED`
- [`operator_token::read_or_create_operator_token`](operator_token.md#read_or_create_operator_token)
- [`operator_token::resolve_operator_token`](operator_token.md#resolve_operator_token)
- [`operator_token::rotate_operator_token`](operator_token.md#rotate_operator_token)
- [`operator_token::ResolveOperatorToken`](operator_token.md#resolveoperatortoken)
- [`password::hash_password`](../bookclerk_secrets/password.md#hash_password)
- [`password::verify_password`](../bookclerk_secrets/password.md#verify_password)
- [`proxy_txn::consume_begin_injection`](../bookclerk_db_exec/proxy_txn.md#consume_begin_injection)
- [`proxy_txn::consume_commit_injection`](../bookclerk_db_exec/proxy_txn.md#consume_commit_injection)
- [`proxy_txn::current_exec_budget`](../bookclerk_db_exec/proxy_txn.md#current_exec_budget)
- [`proxy_txn::inject_atomic_interrupt`](../bookclerk_db_exec/proxy_txn.md#inject_atomic_interrupt)
- [`proxy_txn::inject_atomic_interrupt_after`](../bookclerk_db_exec/proxy_txn.md#inject_atomic_interrupt_after)
- [`proxy_txn::inject_begin_failures`](../bookclerk_db_exec/proxy_txn.md#inject_begin_failures)
- [`proxy_txn::inject_commit_failures`](../bookclerk_db_exec/proxy_txn.md#inject_commit_failures)
- [`proxy_txn::inject_savepoint_release_failures`](../bookclerk_db_exec/proxy_txn.md#inject_savepoint_release_failures)
- [`proxy_txn::inject_savepoint_rollback_failures`](../bookclerk_db_exec/proxy_txn.md#inject_savepoint_rollback_failures)
- [`proxy_txn::is_txn_broken`](../bookclerk_db_exec/proxy_txn.md#is_txn_broken)
- [`proxy_txn::note_begin_failed`](../bookclerk_db_exec/proxy_txn.md#note_begin_failed)
- [`proxy_txn::note_commit_failed`](../bookclerk_db_exec/proxy_txn.md#note_commit_failed)
- [`proxy_txn::query_rows_seen`](../bookclerk_db_exec/proxy_txn.md#query_rows_seen)
- [`proxy_txn::take_txn_fault`](../bookclerk_db_exec/proxy_txn.md#take_txn_fault)
- [`proxy_txn::txn_broken_err`](../bookclerk_db_exec/proxy_txn.md#txn_broken_err)
- [`proxy_txn::AtomicInterruptKind`](../bookclerk_db_exec/proxy_txn.md#atomicinterruptkind)
- [`proxy_txn::AtomicInterruptPhase`](../bookclerk_db_exec/proxy_txn.md#atomicinterruptphase)
- [`proxy_txn::ExecBudget`](../bookclerk_db_exec/proxy_txn.md#execbudget)
- `schema_state::SchemaState`
- `schema_state::SCHEMA_STATE_FROZEN`
- `schema_state::SCHEMA_STATE_UNRELEASED`
- [`scope::RefreshKeeping`](scope.md#refreshkeeping)
- [`scope::SourceScope`](scope.md#sourcescope)
- [`secrets::b64_string_to_bytes`](../bookclerk_secrets/secrets/README.md#b64_string_to_bytes)
- [`secrets::build_sealed_record`](../bookclerk_secrets/secrets/README.md#build_sealed_record)
- [`secrets::bytes_to_b64_string`](../bookclerk_secrets/secrets/README.md#bytes_to_b64_string)
- [`secrets::delete_secret`](secrets.md#delete_secret)
- [`secrets::delete_secrets_for_account`](secrets.md#delete_secrets_for_account)
- [`secrets::get_secret`](secrets.md#get_secret)
- [`secrets::list_secrets`](secrets.md#list_secrets)
- [`secrets::secret_account_type`](../bookclerk_secrets/secrets/secret_account_type.md)
- [`secrets::secret_kind`](../bookclerk_secrets/secrets/secret_kind.md)
- [`secrets::unseal_secret`](../bookclerk_secrets/secrets/README.md#unseal_secret)
- [`secrets::upsert_secret`](secrets.md#upsert_secret)
- [`secrets::EncryptedSecretRecord`](../bookclerk_secrets/secrets/README.md#encryptedsecretrecord)
- [`secrets::SecretStore`](secrets.md#secretstore)
- [`secrets::FORMAT_SEALED_V1`](../bookclerk_secrets/secrets/README.md#format_sealed_v1)
- [`sql_plan::authorize_typed_request`](sql_plan/README.md#authorize_typed_request)
- [`sql_plan::execute_guest_atomic_with`](sql_plan/README.md#execute_guest_atomic_with)
- [`sql_plan::proxy_insert_returning_identity`](sql_plan/README.md#proxy_insert_returning_identity)
- [`sql_plan::proxy_read_kind`](sql_plan/README.md#proxy_read_kind)
- [`sql_plan::proxy_write_kind`](sql_plan/README.md#proxy_write_kind)
- [`sql_plan::unquote_sea_identifiers`](sql_plan/README.md#unquote_sea_identifiers)
- [`sql_plan::validate_plan`](sql_plan/README.md#validate_plan)
- [`sql_plan::wake_page_for_max_binds`](sql_plan/README.md#wake_page_for_max_binds)
- [`sql_plan::AtomicSession`](../bookclerk_db_exec/README.md#atomicsession)
- [`sql_plan::CompiledAtomic`](sql_plan/README.md#compiledatomic)
- `store::event_outbox::EVENT_STREAM_SCAN_FACTOR`
- `store::event_outbox::EVENT_STREAM_SETTLE_SECS`
- `store::library_index::facet_filter_keys`
- `store::library_index::facet_key`
- `store::library_index::genre_facet_values`
- `store::library_index::genre_label_keys`
- `store::library_index::genre_labels`
- `store::library_index::reconcile_browse_revision`
- `store::library_index::sort_title`
- `store::library_index::BrowseOwnerAccounts`
- `store::library_index::BrowseRevisionDecision`
- `store::library_index::FacetValue`
- `store::library_index::FacetValuesOf`
- `store::library_index::FacetValuesPage`
- `store::library_index::LibraryWorkRow`
- `store::library_index::UnheldItem`
- `store::library_index::WorkCursor`
- `store::library_index::WorkFacet`
- `store::library_index::WorkFilter`
- `store::library_index::WorkPage`
- `store::library_index::WorkPageQuery`
- `store::library_index::WorkScope`
- `store::library_index::WorkSort`
- `store::library_index::LIBRARY_INDEX_LAYOUT`
- `store::taste_rows::TASTE_ROWS_LAYOUT`
- `store::work_detail::genre_concepts_of`
- `store::work_detail::EditionDetail`
- `store::work_detail::EditionIdentifier`
- `store::work_detail::EditionListing`
- `store::work_detail::HoldingHolder`
- `store::work_detail::ListingHolding`
- `store::work_detail::StoreGenres`
- `store::work_detail::WorkDetail`
- `store::work_detail::WorkGenre`
- `store::work_search::WorkSearchDoc`
- `store::work_tags::normalize_work_tags`
- `store::work_tags::parse_work_tags_request`
- `store::work_tags::WorkTag`
- `store::work_tags::WorkTagSource`
- `store::work_tags::WorkTagsBody`
- `store::work_tags::WorkTagsRequest`
- `store::work_tags::MAX_WORK_TAGS`
- `store::work_tags::MAX_WORK_TAG_BYTES`
- `store::RecoveryCodeIssue`
- `store::apply_user_states`
- `store::catalog_intake::IntakeItem`
- `store::catalog_intake::IntakeKind`
- `store::catalog_intake::Repointed`
- `store::catalog_listings::CatalogListing`
- `store::catalog_listings::CatalogListingRecord`
- `store::catalog_listings::ListedProduct`
- `store::catalog_listings::ListingDetail`
- `store::catalog_listings::ListingOffer`
- `store::catalog_listings::OfferAudience`
- `store::catalog_listings::RecordedListings`
- `store::catalog_listings::CATALOG_LISTING_REFRESH`
- `store::chapters::copy_source_id`
- `store::chapters::resolve_chapters`
- `store::chapters::Chapter`
- `store::chapters::ChapterCheck`
- `store::chapters::ChapterClaim`
- `store::chapters::ChapterClaimWrite`
- `store::chapters::ChapterDigest`
- `store::chapters::ChapterInput`
- `store::chapters::ChapterList`
- `store::chapters::ChapterSource`
- `store::chapters::ChapterSourceKind`
- `store::chapters::ChapterSpan`
- `store::chapters::ChaptersOutcome`
- `store::chapters::ClaimQuality`
- `store::chapters::EditionChapters`
- `store::chapters::MarkerKind`
- `store::chapters::ProviderQuality`
- `store::chapters::COPY_RUNTIME_TOLERANCE_MS`
- `store::chapters::MAX_CHAPTERS`
- `store::chapters::MAX_CHAPTER_DEPTH`
- `store::chapters::MAX_CHAPTER_START_MS`
- `store::chapters::MAX_CHAPTER_TITLE_BYTES`
- `store::chapters_request::parse_chapter_edit_request`
- `store::chapters_request::parse_chapter_pin_request`
- `store::chapters_request::ChapterEditBody`
- `store::chapters_request::ChapterEditEntry`
- `store::chapters_request::ChapterPinBody`
- `store::chapters_request::ChapterPinRequest`
- `store::chapters_request::MAX_CHAPTER_EDIT_BYTES`
- `store::chapters_request::MAX_CHAPTER_PIN_BYTES`
- `store::chapters_request::MAX_CHAPTER_SOURCE_ID_BYTES`
- `store::copy_retry_delay`
- `store::default_track`
- `store::edition_lookup_backoff`
- `store::entity_pages::BrowseKind`
- `store::entity_pages::EntityBrowseCursor`
- `store::entity_pages::EntityBrowsePage`
- `store::entity_pages::EntityBrowseRow`
- `store::entity_pages::EntityRef`
- `store::entity_pages::EntityStoreText`
- `store::entity_pages::EntityWorks`
- `store::entity_pages::PersonPageRows`
- `store::entity_pages::PersonRole`
- `store::entity_pages::SeriesEntryRow`
- `store::entity_pages::SeriesPageRows`
- `store::entity_pages::MAX_BROWSE_CURSOR_BYTES`
- `store::entity_pages::MAX_BROWSE_CURSOR_FIELD_BYTES`
- `store::event_outbox::deliver_after_for`
- `store::event_outbox::prepare_publish_domain_event`
- `store::event_outbox::EventPruneStep`
- `store::fallback_work_key`
- `store::group_by_track`
- `store::inject_dispatch_page_failures`
- `store::library_model::call_number`
- `store::library_model::edition_id_for_listing`
- `store::library_model::holding_from_book`
- `store::library_model::listing_from_book`
- `store::library_model::TitleQuery`
- `store::library_model::WorkEnrichment`
- `store::listening::ListeningIdentifiers`
- `store::listening::ListeningMatch`
- `store::listening::ListeningProgressWrite`
- `store::overrides::ConflictCursor`
- `store::overrides::PinOutcome`
- `store::overrides::ResolutionConflict`
- `store::overrides::MAX_CONFLICT_PAGE`
- `store::pacing::AccountPaceState`
- `store::pacing::DownloadId`
- `store::pacing::DownloadStarter`
- `store::playback::reaches_end`
- `store::playback::Bookmark`
- `store::playback::NewPlaybackSession`
- `store::playback::PlaybackChange`
- `store::playback::PlaybackEdition`
- `store::playback::PlaybackEvent`
- `store::playback::PlaybackMs`
- `store::playback::PlaybackProgress`
- `store::playback::PlaybackProgressEdit`
- `store::playback::PlaybackSession`
- `store::playback::PlaybackSync`
- `store::playback::PlayerKind`
- `store::playback::ProgressCursor`
- `store::playback::MAX_BOOKMARKS_PER_EDITION`
- `store::playback::MAX_BOOKMARK_TITLE_BYTES`
- `store::playback::MAX_PLAYBACK_MS`
- `store::playback::MAX_PLAYER_NAME_BYTES`
- `store::playback_request::parse_bookmark_edit_request`
- `store::playback_request::parse_new_bookmark_request`
- `store::playback_request::parse_open_session_request`
- `store::playback_request::parse_playback_sync_request`
- `store::playback_request::parse_progress_cursor`
- `store::playback_request::parse_progress_edit_request`
- `store::playback_request::parse_track_path`
- `store::playback_request::progress_cursor_token`
- `store::playback_request::BookmarkEditBody`
- `store::playback_request::BookmarkEditRequest`
- `store::playback_request::NewBookmarkBody`
- `store::playback_request::NewBookmarkRequest`
- `store::playback_request::OpenSessionBody`
- `store::playback_request::OpenSessionRequest`
- `store::playback_request::PlaybackSyncBody`
- `store::playback_request::PlayerKindParam`
- `store::playback_request::ProgressEditBody`
- `store::playback_request::TrackPath`
- `store::playback_request::MAX_EDITION_ID_BYTES`
- `store::playback_request::MAX_PLAYBACK_BODY_BYTES`
- `store::playback_request::MAX_PLAYBACK_SYNC_BYTES`
- `store::playback_request::MAX_PLAYBACK_TRACKS`
- `store::playback_request::MAX_PROGRESS_CURSOR_BYTES`
- `store::player_cards::NewPlayerCard`
- `store::player_cards::PlayerCard`
- `store::player_cards::PlayerCardTokens`
- `store::player_cards::PlayerPassword`
- `store::player_cards::MAX_PLAYER_PASSWORDS`
- `store::player_cards::MAX_PLAYER_PASSWORD_LABEL_BYTES`
- `store::player_cards::PLAYER_ACCESS_TTL_SECS`
- `store::player_cards::PLAYER_REFRESH_GRACE_SECS`
- `store::player_cards::PLAYER_REFRESH_TTL_DAYS`
- `store::player_catalog::PlayerCatalogTotals`
- `store::player_catalog::PlayerFacet`
- `store::player_catalog::PlayerItem`
- `store::plugin_databases::PluginDatabaseRecord`
- `store::plugin_kv::KvEntry`
- `store::plugin_kv::KvListPage`
- `store::plugin_kv::KvPutOutcome`
- `store::plugin_kv::KvWriteSpec`
- `store::plugin_kv::KV_LIST_DEFAULT_LIMIT`
- `store::retention::RecordPruneStep`
- `store::retention::AUDIT_RETENTION_DAYS`
- `store::retention::CONFIGURATION_CHANGE_RETENTION_DAYS`
- `store::retention::STORAGE_SCAN_STALE_DAYS`
- `store::retention::TOKEN_HISTORY_DAYS`
- `store::retention::UPLOAD_HISTORY_DAYS`
- `store::scan_state::plan_pass`
- `store::scan_state::PassStart`
- `store::scan_state::QualityCheckState`
- `store::scan_state::ScanState`
- `store::scan_state::FULL_PASS_INTERVAL`
- `store::scan_state::RESUME_CURSOR_TTL`
- `store::set_dispatch_chunk_for_test`
- `store::store_entities::FillTarget`
- `store::store_entities::RelationKind`
- `store::store_entities::StoreEntityKey`
- `store::store_entities::StoreEntityKindKey`
- `store::store_entities::StoreEntityProfile`
- `store::usage::next_usage_day`
- `store::usage::usage_day`
- `store::user_title_state::FieldEdit`
- `store::user_title_state::UserStateEdit`
- `store::wish_satisfied`
- `store::work_split::parse_work_split_request`
- `store::work_split::SplitOutcome`
- `store::work_split::WorkSplitBody`
- `store::work_split::WorkSplitRequest`
- `store::work_split::MAX_SPLIT_EXPRESSIONS`
- `store::work_split::MAX_SPLIT_EXPRESSION_ID_BYTES`
- `store::AcquireTitle`
- `store::AcquireTitlePage`
- `store::AcquireWriter`
- `store::AcquiredTitleKey`
- `store::AcquiredTitleKeyPage`
- `store::AudioStream`
- `store::CandidateRef`
- `store::CandidateStore`
- `store::ChangedObject`
- `store::CopyHolder`
- `store::CopyState`
- `store::DestinationFeed`
- `store::DiscoverSubject`
- `store::EditionAcquisition`
- `store::EditionAsin`
- `store::EditionCopy`
- `store::EditionEnrichment`
- `store::EditionFile`
- `store::EditionLookup`
- `store::EditionLookupOutcome`
- `store::EnrichAttemptOutcome`
- `store::EnrichCandidate`
- `store::EnrichCandidatePage`
- `store::FeedGuard`
- `store::FeedState`
- `store::FeedWork`
- `store::FileOwner`
- `store::FileProbe`
- `store::FileRole`
- `store::Follow`
- `store::FollowChoice`
- `store::FollowKind`
- `store::FollowRow`
- `store::FollowSet`
- `store::FollowedWorks`
- `store::HeldIdentifiers`
- `store::HeldTracks`
- `store::HoldingSelection`
- `store::LibraryStore`
- `store::LostCopies`
- `store::NewBook`
- `store::NewListeningProgress`
- `store::NewTitleRequest`
- `store::NewTitleRequestSource`
- `store::NodeHoldingSelection`
- `store::PersonLink`
- `store::PersonOutboxPage`
- `store::PersonReceipt`
- `store::PlacedFeedWork`
- `store::ProbedAudioFile`
- `store::QueueRank`
- `store::RecordedFile`
- `store::RecordingKind`
- `store::RecordingTrack`
- `store::SavedFilterRecord`
- `store::ScannedTitle`
- `store::SeedScope`
- `store::SeenObject`
- `store::StoreCallHit`
- `store::StoreFeed`
- `store::StoredCandidate`
- `store::StoredDiscoverTaste`
- `store::StoredFeed`
- `store::StoredQueueRank`
- `store::TasteBase`
- `store::TasteGeneration`
- `store::TasteInputDigest`
- `store::TasteInputFence`
- `store::TastePublication`
- `store::TastePublished`
- `store::TasteRevision`
- `store::TitleHolding`
- `store::TrackGroup`
- `store::TrackWork`
- `store::UnlabelledAudio`
- `store::UnprobedFile`
- `store::UserBookFields`
- `store::WishWork`
- `store::WorkRecording`
- `store::ACQUIRED_KEYS_MAX_PAGE`
- `store::ACQUIRE_WRITER`
- `store::COPY_RETRY_BASE_DELAY`
- `store::COPY_RETRY_MAX_DELAY`
- `store::EDITION_LOOKUP_REFRESH`
- `store::HOLDING_REMOVED`
- `store::MAX_COPY_ATTEMPTS`
- `store::MAX_FOLLOWS`
- `store::MAX_LOOKUP_AUDIO_ISBNS`
- `store::MAX_QUEUE_REASONS`
- `store::OBJECT_TOMBSTONE_DAYS`
- `store::linked_source`
- `store::linked_store_key`
- `store::parse_linked_store_key`
- `store::LinkedRow`
- `store::LINKED_CARD_TTL`
- `store::LINKED_FEED_EVERY`
- `store::LINKED_SOURCE_PREFIX`
- `store::LINKED_STORE_PREFIX`
- `store::parse_follow_request`
- `store::parse_series_wish_request`
- `store::FollowEntityId`
- `store::FollowRequest`
- `store::SeriesWishRequest`
- `store::MAX_FOLLOW_ID_BYTES`
- `store::MAX_TRACK_KEY_BYTES`
- `store::parse_preferences_patch`
- `store::PatchPreferencesBody`
- `store::parse_taste_axis_request`
- `store::parse_taste_radar_request`
- `store::parse_taste_settings_request`
- `store::AxisChoiceBody`
- `store::RadarBook`
- `store::RadarRequest`
- `store::TasteSettingsBody`
- `store::MAX_RADAR_TITLE_BYTES`
- `store::passage_backoff`
- `store::NewVector`
- `store::PassageWork`
- `store::SpaceCoverage`
- `store::StampedVector`
- `store::StoredPassage`
- `store::VectorSpace`
- `store::WorkPassageOutcome`
- `store::PASSAGE_BASE_BACKOFF`
- `store::PASSAGE_MAX_BACKOFF`
- `store::PASSAGE_REFRESH`
- `store::VECTOR_KIND_NARRATIVE`
- `store::VECTOR_KIND_TEXT`
- `store::VECTOR_KIND_WORK`
- `store::CompletedRecovery`
- `store::OwedRecoveryNotice`
- `store::RecoveryCompletion`
- `store::RecoveryRefusal`
- `store::RECOVERY_NOTICE_INTERVAL`
- `store::LibraryPrior`
- `store::TasteAxisChange`
- `store::TasteAxisChoice`
- `store::TasteAxisId`
- `store::TasteChoices`
- `store::TasteImportance`
- `store::TasteWorkId`
- `store::MAX_TASTE_AXIS_CHOICES`
- `store::MAX_TASTE_AXIS_NAME_CHARS`
- `store::MAX_TASTE_EXCLUSIONS`
- `store::NotifyCursor`
- `store::NotifyPage`
- `store::NotifyQueueLimits`
- `store::MAX_NOTIFY_PAGE`
- [`token_hash::derive_claim_password_fingerprint`](../bookclerk_secrets/token_hash.md#derive_claim_password_fingerprint)
- [`token_hash::derive_claim_session_token`](../bookclerk_secrets/token_hash.md#derive_claim_session_token)
- [`token_hash::hash_token`](../bookclerk_secrets/token_hash.md#hash_token)
- [`token_hash::parse_claim_redeem_nonce`](../bookclerk_secrets/token_hash.md#parse_claim_redeem_nonce)
- [`token_hash::CLAIM_REDEEM_NONCE_HEX_LEN`](../bookclerk_secrets/token_hash.md#claim_redeem_nonce_hex_len)

## Modules

- [`column_read`](column_read.md): Column reads that stay correct on the host's proxied store connection.
- [`commit_signal`](commit_signal.md): Post-commit signals: in-process wake-ups for the host's background workers when a write they care about commits.
- [`email`](email.md): Contact-email normalization and library-backed validation.
- [`entities`](entities/README.md): SeaORM entities mirroring the greenfield schema in `crate::migrations`.
- [`library_link`](library_link.md): Named-atomic parameters for writing a resolved listing.
- [`migrations`](migrations.md): Host library schema: frozen plan steps plus the unreleased development pack.
- [`notifications`](notifications.md): Notifications: the router's rules and the shapes the library stores (`docs/adr/notifications.md`, `docs/server/notifications.md`).
- [`operator_token`](operator_token.md): Durable operator API token in `encrypted_secrets`.
- [`pacing`](pacing.md): Download pacing per store account: the limits, the operator's override, and the decision whether a download may start now.
- [`proxy_txn`](proxy_txn.md): Fail-closed transaction injects re-exported from `bookclerk_db_exec`.
- [`quality`](quality.md): When a store's offer is a better file than the one the library holds.
- [`scope`](scope.md): Plugin-scoped library access.
- [`secrets`](secrets.md): Encrypted secrets store: the `encrypted_secrets` table half.
- [`sql_plan`](sql_plan/README.md): Host-owned generic SQL atomic plans for database adapters. Host-owned SQL atomic plans for database plugins.
- [`store_txn`](store_txn.md): Named, deadline-bound store transactions (BookclerkSQL v2).
- [`test_support`](test_support/README.md): A library store that behaves like one opened on an external database plugin, for tests.
- [`unsubscribe`](unsubscribe.md): One-click unsubscribe tokens: the link a patron notification carries so its recipient can stop that notification type at that address without signing in (RFC 8058).
- [`atomic_status`](atomic_status.md): Application status strings produced by host plan interpretation.

## Traits

### AtomicTxnBackend

```rust
pub trait AtomicTxnBackend: Send + Sync {
    fn delete_user<'life0, 'async_trait>(
        &'life0 self,
        id: i64,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn set_user_status<'life0, 'async_trait>(
        &'life0 self,
        id: i64,
        status: UserStatus,
    ) -> Pin<Box<dyn Future<Output = Result<UserRecord>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn set_user_password_hash<'life0, 'life1, 'async_trait>(
        &'life0 self,
        id: i64,
        password_hash: Option<&'life1 str>,
    ) -> Pin<Box<dyn Future<Output = Result<UserRecord>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn set_user_role<'life0, 'async_trait>(
        &'life0 self,
        id: i64,
        role: UserRole,
    ) -> Pin<Box<dyn Future<Output = Result<UserRecord>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn redeem_claim_ticket_to_session<'life0, 'life1, 'life2, 'life3, 'life4, 'life5, 'async_trait>(
        &'life0 self,
        token_hash: &'life1 str,
        session_hash: &'life2 str,
        expires_at: DateTime<Utc>,
        client: Option<&'life3 SessionClientInfo>,
        new_password_hash: Option<&'life4 str>,
        password_fingerprint: Option<&'life5 str>,
    ) -> Pin<Box<dyn Future<Output = Result<PortalIdentity>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,
        'life3: 'async_trait,
        'life4: 'async_trait,
        'life5: 'async_trait,;
    fn take_oidc_rp_state<'life0, 'life1, 'life2, 'async_trait>(
        &'life0 self,
        state_hash: &'life1 str,
        call: &'life2 ConsumeCallId,
    ) -> Pin<Box<dyn Future<Output = Result<Option<(String, String, String, String, Option<i64>)>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,;
    fn take_webauthn_challenge<'life0, 'life1, 'life2, 'life3, 'async_trait>(
        &'life0 self,
        challenge_id: &'life1 str,
        kind: &'life2 str,
        call: &'life3 ConsumeCallId,
    ) -> Pin<Box<dyn Future<Output = Result<Option<(Option<i64>, String)>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,
        'life3: 'async_trait,;
    fn enqueue_job<'life0, 'async_trait>(
        &'life0 self,
        spec: EnqueueJobSpec,
    ) -> Pin<Box<dyn Future<Output = Result<EnqueueOutcome>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn reserve_job_temp_path<'life0, 'life1, 'life2, 'async_trait>(
        &'life0 self,
        job_id: &'life1 str,
        path: &'life2 str,
        reserved_bytes: u64,
        quota_bytes: u64,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,;
    fn confirm_totp_enrollment<'life0, 'life1, 'async_trait>(
        &'life0 self,
        user_id: i64,
        record: &'life1 EncryptedSecretRecord,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn disable_user_totp<'life0, 'async_trait>(
        &'life0 self,
        user_id: i64,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn publish_domain_event<'life0, 'async_trait>(
        &'life0 self,
        spec: PublishDomainEventSpec,
    ) -> Pin<Box<dyn Future<Output = Result<PublishDomainEventOutcome>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn set_acquire_status<'life0, 'life1, 'life2, 'life3, 'async_trait>(
        &'life0 self,
        holding: &'life1 TitleHolding,
        status: AcquireStatus,
        storage_key: Option<&'life2 str>,
        error_message: Option<&'life3 str>,
        event: PublishDomainEventSpec,
        guard: AcquireWriteGuard,
    ) -> Pin<Box<dyn Future<Output = Result<bool>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,
        'life3: 'async_trait,;
    fn dispatch_event_deliveries<'life0, 'life1, 'life2, 'life3, 'async_trait>(
        &'life0 self,
        event_id: &'life1 str,
        subscribers: &'life2 [EventSubscriber],
        operation_id: &'life3 str,
        mark_dispatched: bool,
    ) -> Pin<Box<dyn Future<Output = Result<u32>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,
        'life3: 'async_trait,;
    fn link_listing<'life0, 'async_trait>(
        &'life0 self,
        params: ListingLinkParams,
    ) -> Pin<Box<dyn Future<Output = Result<String>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn write_credits<'life0, 'async_trait>(
        &'life0 self,
        params: CreditBatchParams,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn claim_event_delivery<'life0, 'life1, 'life2, 'life3, 'life4, 'life5, 'async_trait>(
        &'life0 self,
        delivery_id: &'life1 str,
        owner: &'life2 str,
        lease_secs: u64,
        operation_id: &'life3 str,
        plugin_id: &'life4 str,
        resource_class: &'life5 str,
        max_in_flight: u32,
    ) -> Pin<Box<dyn Future<Output = Result<Option<EventDeliveryRecord>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,
        'life3: 'async_trait,
        'life4: 'async_trait,
        'life5: 'async_trait,;
}
```

Backend that runs `crate::LibraryStore` named security operations as a
single guest atomic batch.

Implementations must preserve the same fail-closed semantics as the SeaORM
path: last-owner refusals mutate nothing; a failed claim redeem must not
consume the ticket or write a password/session; consume-once OIDC/WebAuthn
rows must not be observable by a concurrent caller; TOTP enroll/disable must
keep `encrypted_secrets` and `users.totp_enabled` in the same transaction.

#### AtomicTxnBackend::delete_user

```rust
fn delete_user<'life0, 'async_trait>(
    &'life0 self,
    id: i64,
) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Delete a first-party user and personal data (last-owner guarded).

#### AtomicTxnBackend::set_user_status

```rust
fn set_user_status<'life0, 'async_trait>(
    &'life0 self,
    id: i64,
    status: UserStatus,
) -> Pin<Box<dyn Future<Output = Result<UserRecord>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Set user status (`active` / `disabled`; last-owner guarded).

#### AtomicTxnBackend::set_user_password_hash

```rust
fn set_user_password_hash<'life0, 'life1, 'async_trait>(
    &'life0 self,
    id: i64,
    password_hash: Option<&'life1 str>,
) -> Pin<Box<dyn Future<Output = Result<UserRecord>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Set or clear the Argon2id password hash and bump `security_version`.

#### AtomicTxnBackend::set_user_role

```rust
fn set_user_role<'life0, 'async_trait>(
    &'life0 self,
    id: i64,
    role: UserRole,
) -> Pin<Box<dyn Future<Output = Result<UserRecord>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Set user role (last-owner guarded on demotion).

#### AtomicTxnBackend::redeem_claim_ticket_to_session

```rust
fn redeem_claim_ticket_to_session<'life0, 'life1, 'life2, 'life3, 'life4, 'life5, 'async_trait>(
    &'life0 self,
    token_hash: &'life1 str,
    session_hash: &'life2 str,
    expires_at: DateTime<Utc>,
    client: Option<&'life3 SessionClientInfo>,
    new_password_hash: Option<&'life4 str>,
    password_fingerprint: Option<&'life5 str>,
) -> Pin<Box<dyn Future<Output = Result<PortalIdentity>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
    'life3: 'async_trait,
    'life4: 'async_trait,
    'life5: 'async_trait,
```

Consume a claim ticket, optionally set a first password, mint a session.

#### AtomicTxnBackend::take_oidc_rp_state

```rust
fn take_oidc_rp_state<'life0, 'life1, 'life2, 'async_trait>(
    &'life0 self,
    state_hash: &'life1 str,
    call: &'life2 ConsumeCallId,
) -> Pin<Box<dyn Future<Output = Result<Option<(String, String, String, String, Option<i64>)>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
```

Consume a one-time OIDC RP state. `Ok(None)` if missing, expired or
consumed by another request.

`call` is the request's id: a retry with the same id replays the
first attempt's payload (see [`crate::db_consume_operation_id`](#db_consume_operation_id)).
Tuple is `(provider_id, pkce_verifier, nonce, purpose, user_id)`.

#### AtomicTxnBackend::take_webauthn_challenge

```rust
fn take_webauthn_challenge<'life0, 'life1, 'life2, 'life3, 'async_trait>(
    &'life0 self,
    challenge_id: &'life1 str,
    kind: &'life2 str,
    call: &'life3 ConsumeCallId,
) -> Pin<Box<dyn Future<Output = Result<Option<(Option<i64>, String)>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
    'life3: 'async_trait,
```

Consume a one-time WebAuthn challenge. `Ok(None)` if missing,
expired or consumed by another request.

`call` is the request's id: a retry with the same id replays the
first attempt's payload (see [`crate::db_consume_operation_id`](#db_consume_operation_id)).
Tuple is `(user_id, state_json)`.

#### AtomicTxnBackend::enqueue_job

```rust
fn enqueue_job<'life0, 'async_trait>(
    &'life0 self,
    spec: EnqueueJobSpec,
) -> Pin<Box<dyn Future<Output = Result<EnqueueOutcome>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Admit a durable job in one atomic transaction.

#### AtomicTxnBackend::reserve_job_temp_path

```rust
fn reserve_job_temp_path<'life0, 'life1, 'life2, 'async_trait>(
    &'life0 self,
    job_id: &'life1 str,
    path: &'life2 str,
    reserved_bytes: u64,
    quota_bytes: u64,
) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
```

Reserve scratch-quota bytes for `path` on `job_id`.

#### AtomicTxnBackend::confirm_totp_enrollment

```rust
fn confirm_totp_enrollment<'life0, 'life1, 'async_trait>(
    &'life0 self,
    user_id: i64,
    record: &'life1 EncryptedSecretRecord,
) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Promote a sealed TOTP secret to `primary` and set `totp_enabled`.

#### AtomicTxnBackend::disable_user_totp

```rust
fn disable_user_totp<'life0, 'async_trait>(
    &'life0 self,
    user_id: i64,
) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Delete TOTP secrets and clear `totp_enabled`.

#### AtomicTxnBackend::publish_domain_event

```rust
fn publish_domain_event<'life0, 'async_trait>(
    &'life0 self,
    spec: PublishDomainEventSpec,
) -> Pin<Box<dyn Future<Output = Result<PublishDomainEventOutcome>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Persist a domain event in the outbox.

#### AtomicTxnBackend::set_acquire_status

```rust
fn set_acquire_status<'life0, 'life1, 'life2, 'life3, 'async_trait>(
    &'life0 self,
    holding: &'life1 TitleHolding,
    status: AcquireStatus,
    storage_key: Option<&'life2 str>,
    error_message: Option<&'life3 str>,
    event: PublishDomainEventSpec,
    guard: AcquireWriteGuard,
) -> Pin<Box<dyn Future<Output = Result<bool>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
    'life3: 'async_trait,
```

Write an edition's acquire state for the account holding that made
the write, and publish its event, in one batch.

Only the holding that acquired an edition, while it exists, changes
it. `guard` narrows the write further, decided in the batch
([`crate::AcquireWriteGuard`](#acquirewriteguard)).

##### Returns

For [`crate::AcquireWriteGuard::ReleaseUnstored`](#acquirewriteguard), true exactly when
the release applied (its row update and event), false when the guard
kept it from applying. For [`crate::AcquireWriteGuard::Plain`](#acquirewriteguard), true
only says the holding still held the edition: the event may be
published while the row keeps another live holding's acquired state,
so it is not a row-change signal.

##### Errors

Returns `crate::LibraryError::NotFound` when the holding no longer
holds the edition, or the database error.

#### AtomicTxnBackend::dispatch_event_deliveries

```rust
fn dispatch_event_deliveries<'life0, 'life1, 'life2, 'life3, 'async_trait>(
    &'life0 self,
    event_id: &'life1 str,
    subscribers: &'life2 [EventSubscriber],
    operation_id: &'life3 str,
    mark_dispatched: bool,
) -> Pin<Box<dyn Future<Output = Result<u32>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
    'life3: 'async_trait,
```

Create deliveries for `subscribers`. `mark_dispatched` finishes the parent event.

#### AtomicTxnBackend::link_listing

```rust
fn link_listing<'life0, 'async_trait>(
    &'life0 self,
    params: ListingLinkParams,
) -> Pin<Box<dyn Future<Output = Result<String>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Write one resolved listing as one guarded batch.

Returns the batch status: `ok`, or `retry` when another writer
changed the rows the plan was resolved against.

#### AtomicTxnBackend::write_credits

```rust
fn write_credits<'life0, 'async_trait>(
    &'life0 self,
    params: CreditBatchParams,
) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Write one batch of contributors, credits, series and series entries.

#### AtomicTxnBackend::claim_event_delivery

```rust
fn claim_event_delivery<'life0, 'life1, 'life2, 'life3, 'life4, 'life5, 'async_trait>(
    &'life0 self,
    delivery_id: &'life1 str,
    owner: &'life2 str,
    lease_secs: u64,
    operation_id: &'life3 str,
    plugin_id: &'life4 str,
    resource_class: &'life5 str,
    max_in_flight: u32,
) -> Pin<Box<dyn Future<Output = Result<Option<EventDeliveryRecord>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
    'life3: 'async_trait,
    'life4: 'async_trait,
    'life5: 'async_trait,
```

CAS-claim one pending delivery after the host has filtered eligibility.

Implemented by: `NamedAtomicBackend<R>`

### TypedAtomicExec

```rust
pub trait TypedAtomicExec: Send + Sync {
    fn execute_typed<'life0, 'async_trait>(
        &'life0 self,
        envelope: AdapterExecuteRequest,
    ) -> Pin<Box<dyn Future<Output = Result<ExecuteReply, PluginError>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Runs a host-authorized typed [`bookclerk_plugin_abi::ExecuteRequest`](../bookclerk_plugin_abi_sql/db_execute.md#executerequest) as one guest `executeAtomic`.

First-party hosts attach this alongside [`AtomicTxnBackend`](#atomictxnbackend) so granted job
sessions do not round-trip through the SeaORM proxy (`BEGIN` + nested
`query`/`execute`). In-process tests leave it unset and run the same
request on the local connection.

#### TypedAtomicExec::execute_typed

```rust
fn execute_typed<'life0, 'async_trait>(
    &'life0 self,
    envelope: AdapterExecuteRequest,
) -> Pin<Box<dyn Future<Output = Result<ExecuteReply, PluginError>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Executes `req` as one typed atomic batch.

##### Errors

Returns a plugin ABI error when validation, transport, or the engine
rejects the batch.

Implemented by: `ProfileExec`

### AdapterUnitHandles

```rust
pub trait AdapterUnitHandles: Send + Sync {
    fn open_read_view<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<UnitHandle>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn open_staged_unit<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<UnitHandle>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn can_rebind(&self) -> bool;
    fn rebind<'life0, 'life1, 'async_trait>(
        &'life0 self,
        unit_ref: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
}
```

Opens adapter-held unit handles for one logical database unit.

#### AdapterUnitHandles::open_read_view

```rust
fn open_read_view<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<UnitHandle>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Opens a consistent, read-only view of the unit.

##### Errors

Returns when the adapter cannot provide one (`unsupported` without
`consistentBackupRead`) or the call fails.

#### AdapterUnitHandles::open_staged_unit

```rust
fn open_staged_unit<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<UnitHandle>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Opens a fresh, empty staging unit beside the live one.

##### Errors

Returns when the adapter cannot provide one (`unsupported` without
`atomicUnitRestore`) or the call fails.

#### AdapterUnitHandles::can_rebind

```rust
fn can_rebind(&self) -> bool
```

Whether [`AdapterUnitHandles::rebind`](#adapterunithandlesrebind) can point the live binding at a
new unit. A staged unit that does not replace the live one in place is
refused before anything is written when this is false.

#### AdapterUnitHandles::rebind

```rust
fn rebind<'life0, 'life1, 'async_trait>(
    &'life0 self,
    unit_ref: &'life1 str,
) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Points the live binding at `unit_ref`, the new unit a staged commit
created, then drops the unit it replaced. Afterwards either the
binding names the new unit or it still names the old one, which is
then untouched.

##### Errors

Returns when the binding cannot be repointed; the old unit is then
still live and the new one is dropped when possible.

### UnitHandleControl

```rust
pub trait UnitHandleControl: Send + Sync {
    fn commit<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<StagedUnitCommit>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn close<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Commits or releases one open handle.

#### UnitHandleControl::commit

```rust
fn commit<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<StagedUnitCommit>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Atomically makes a staged unit the live unit and closes the handle.

##### Errors

Returns when the swap fails; the live unit is then unchanged.

#### UnitHandleControl::close

```rust
fn close<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Releases a read view or discards an uncommitted staged unit.

##### Errors

Returns when the adapter cannot release the handle.

### UnitRebind

```rust
pub trait UnitRebind: Send + Sync {
    fn rebind<'life0, 'life1, 'async_trait>(
        &'life0 self,
        unit_ref: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
}
```

Repoints one logical database at a new adapter unit after a staged
restore committed into it (`replacesInPlace = false`), for example a new
database. The host implements it: config for the library unit, the
plugin database registry for a binding.

#### UnitRebind::rebind

```rust
fn rebind<'life0, 'life1, 'async_trait>(
    &'life0 self,
    unit_ref: &'life1 str,
) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Points the binding at `unit_ref` and drops the unit it replaced.

##### Errors

Returns when the binding cannot be repointed; the old unit is then
still live.

### NamedAtomicRunner

```rust
pub trait NamedAtomicRunner: Send + Sync {
    fn run_compiled<'life0, 'async_trait>(
        &'life0 self,
        compiled: CompiledAtomic,
        operation_id: String,
    ) -> Pin<Box<dyn Future<Output = Result<DbAtomicResult>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Runs one compiled named plan as a single atomic batch.

A runner is the transport under a [`NamedAtomicBackend`]: it receives the
plan the backend compiled and answers with the interpreted result. It
must apply the whole plan or none of it, and must return application
outcomes (`notFound`, `lastOwner`, `empty`, …) as the result's status,
not as errors.

#### NamedAtomicRunner::run_compiled

```rust
fn run_compiled<'life0, 'async_trait>(
    &'life0 self,
    compiled: CompiledAtomic,
    operation_id: String,
) -> Pin<Box<dyn Future<Output = Result<DbAtomicResult>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Runs `compiled` under `operation_id`, the idempotency key a retry
after a lost reply resumes.

##### Errors

Returns `LibraryError::LimitExceeded` when the plan or its result
exceeds a negotiated cap, `LibraryError::Unavailable` when the reply
was lost and the batch may have been applied, and another
`LibraryError` when the engine refused the batch.

Implemented by: `InProcessSqlite`, `ProfileAtomic`

## Structs

### DbAtomicResult

```rust
pub struct DbAtomicResult {
    pub status: String,
    pub payload: Option<Value>,
    pub operation_id: String,
    pub replayed: bool,
    pub receipt_created_at: Option<String>,
    pub timing: Option<DbTiming>,
}
```

Host-interpreted result of a named atomic operation.

**Fields**

- `status`: Application outcome (`ok`, `empty`, `notFound`, `lastOwner`, …).
- `payload`: Op-specific record when `status` is `ok`, or the existing record a
  `duplicate` folded into (`enqueueJob`, `publishDomainEvent`).
- `operation_id`: Echo of the request `operationId`.
- `replayed`: True when this result was loaded from a durable receipt.
- `receipt_created_at`: RFC 3339 timestamp when the receipt was first written.
- `timing`: Handler/engine timing. Not hashed for idempotency.

#### DbAtomicResult::ok

```rust
pub fn ok(payload: JsonValue) -> Self
```

Successful operation with a JSON payload.

#### DbAtomicResult::ok_unit

```rust
pub fn ok_unit() -> Self
```

Successful operation with no payload (`deleteUser`).

#### DbAtomicResult::with_status

```rust
pub fn with_status(status: &str) -> Self
```

Application failure or empty consume-once result (no payload).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### LosingCopy

```rust
pub struct LosingCopy {
    pub destination: String,
    pub write_id: String,
}
```

The stored copy a release sets aside: the copy at `destination` as it
was read, identified by its `write_id`.

Every copy write sets a fresh `write_id`, so a copy at that destination
written since (an acquire stored it again, even within the same second)
counts as stored.

**Fields**

- `destination`: The destination whose copy is being lost.
- `write_id`: The copy's `edition_copies.write_id` when it was read.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### BackendMigrateOptions

```rust
pub struct BackendMigrateOptions {
    pub dry_run: bool,
    pub force: bool,
}
```

Options for a backend-to-backend library copy.

**Fields**

- `dry_run`: When true, report counts only — do not write to the destination.
- `force`: Allow copying into a destination that already has library rows.

Implements: `Clone`, `Debug`

### BackendMigrateSummary

```rust
pub struct BackendMigrateSummary {
    pub tables: BTreeMap<String, usize>,
    pub dry_run: bool,
}
```

Per-table row counts copied (or that would be copied in dry-run mode).

**Fields**

- `tables`: Map of table name → rows copied (or counted in dry-run).
  `plugin_artifacts` counts archives; their chunks are not counted.
- `dry_run`: When true, counts rows without writing to the destination.

#### BackendMigrateSummary::total_rows

```rust
pub fn total_rows(&self) -> usize
```

Sums row counts across all tables in the summary, leaving out
`plugin_artifacts`, which counts archives rather than rows.

Implements: `Clone`, `Debug`, `Default`, `Serialize`

### BackupRepository

```rust
pub struct BackupRepository {
    /* private fields */
}
```

On-disk backup repository rooted at `files_dir/backups`.

#### BackupRepository::open

```rust
pub fn open(files_dir: &Path) -> Result<Self>
```

Opens (creating) the repository under `files_dir/backups`.

##### Errors

Returns when the backups directory cannot be created.

#### BackupRepository::open_root

```rust
pub fn open_root(root: &Path) -> Result<Self>
```

Opens `root` as a backups repository (`manifests/` + `objects/`).

##### Errors

Returns when the directories cannot be created.

#### BackupRepository::root

```rust
pub fn root(&self) -> &Path
```

Repository root (`…/backups`).

#### BackupRepository::lock_exclusive

```rust
pub fn lock_exclusive(&self) -> Result<RepoLockGuard<'_>>
```

Exclusive lock covering object publication and GC/prune.

Same-thread reentry is allowed so [`Self::put_object`](#backuprepositoryput_object) can nest under a
backup that already holds the lock. Other threads wait. Other processes
block on `backups/.lock`.

##### Errors

Returns when the lock file cannot be created or flocked.

#### BackupRepository::put_object

```rust
pub fn put_object(&self, object: &CanonicalObject) -> Result<String>
```

Writes `object` if missing. Returns the uncompressed SHA-256 hex.

The write uses a unique same-directory temp file, fsyncs it, then
installs with a no-clobber hard link. An existing object is reused only
after its bytes verify; a truncated or corrupt file is replaced.

##### Errors

Returns when encoding, compression, or the filesystem write fails.

#### BackupRepository::get_object

```rust
pub fn get_object(&self, digest: &str) -> Result<CanonicalObject>
```

Loads and verifies one object by uncompressed digest.

##### Errors

Returns when the object is missing, corrupt, or the digest mismatches.

#### BackupRepository::object_exists

```rust
pub fn object_exists(&self, digest: &str) -> bool
```

True when an object file exists (does not imply the bytes are valid).

#### BackupRepository::publish_manifest

```rust
pub fn publish_manifest(&self, manifest: &BackupManifest) -> Result<PathBuf>
```

Publishes `manifest` only after all referenced objects exist **and**
verify.

Writes JSON then a sibling `.sha256` of the exact file bytes. Incomplete
staging uses `manifests/.staging-<id>.json` and is ignored by list/GC.

##### Errors

Returns when a referenced object is missing or corrupt, or the
filesystem write fails.

#### BackupRepository::read_manifest

```rust
pub fn read_manifest(&self, id: &str) -> Result<BackupManifest>
```

Reads and integrity-checks a published manifest.

##### Errors

Returns when the file is missing, JSON is malformed, the sidecar hash
mismatches, or the embedded id does not match the filename.

#### BackupRepository::list_manifests

```rust
pub fn list_manifests(&self) -> Vec<BackupManifest>
```

Lists published recovery-point manifests oldest-first. Staging files
and unreadable manifests are skipped.

#### BackupRepository::list_manifests_strict

```rust
pub fn list_manifests_strict(&self) -> Result<Vec<BackupManifest>>
```

Lists every published recovery-point manifest, failing if any cannot
be verified. Staging files (dot-prefixed) are ignored.

Use this for prune/GC. [`Self::list_manifests`](#backuprepositorylist_manifests) stays best-effort for
non-destructive listing.

##### Errors

Returns when the manifests directory cannot be read, a published
`*.json` fails [`Self::read_manifest`](#backuprepositoryread_manifest), or an unexpected non-sidecar
file is present.

#### BackupRepository::delete_manifest

```rust
pub fn delete_manifest(&self, id: &str) -> Result<bool>
```

Deletes one published manifest (not its objects). Returns whether a
file was removed.

##### Errors

Returns when the id is unsafe or unlink fails for a reason other than
not found.

#### BackupRepository::gc_unreferenced_objects

```rust
pub fn gc_unreferenced_objects(&self) -> Result<usize>
```

Deletes objects not referenced by any retained published manifest.

Reachability is computed from a **strict** enumeration of published
manifests. An unreadable retained manifest fails closed instead of
treating its objects as garbage.

##### Errors

Returns when a published manifest cannot be verified, a directory
cannot be read, or an unreferenced object cannot be unlinked.

Implements: `Clone`, `Debug`

### BackupListEntry

```rust
pub struct BackupListEntry {
    pub manifest: BackupManifest,
}
```

Catalog entry used by `bookclerk db backup list`.

**Fields**

- `manifest`: Parsed manifest.

Implements: `Clone`, `Debug`

### BackupManifest

```rust
pub struct BackupManifest {
    pub format_version: u32,
    pub id: String,
    pub created_at: String,
    pub schema_state: String,
    pub schema_checksum: Option<String>,
    pub frozen_version: Option<i64>,
    pub sql_contract_version: u32,
    pub app_version: String,
    pub reason: BackupReason,
    pub migrate_to: i64,
    pub include_plugin_databases: bool,
    pub units: Vec<BackupUnit>,
}
```

On-disk recovery-point metadata (`manifests/<id>.json`).

**Fields**

- `format_version`: Catalog format (`1` for content-addressed canonical objects).
- `id`: Stable recovery-point id (UUID).
- `created_at`: RFC 3339 UTC timestamp.
- `schema_state`: `SchemaState::display` at capture.
- `schema_checksum`: SHA-256 recorded on the library schema state marker.
- `frozen_version`: Frozen revision when the source library was frozen.
- `sql_contract_version`: Bookclerk SQL contract of the library unit.
- `app_version`: Bookclerk version that wrote the backup.
- `reason`: Operator vs automatic.
- `migrate_to`: Target frozen version a following migrate step was heading toward.
- `include_plugin_databases`: When true, every registered plugin binding was required at capture.
- `units`: Logical database units (library first).

#### BackupManifest::referenced_objects

```rust
pub fn referenced_objects(&self) -> BTreeSet<String>
```

Union of every object digest referenced by this recovery point.

#### BackupManifest::library_unit

```rust
pub fn library_unit(&self) -> Result<&BackupUnit>
```

Library unit from this manifest.

##### Errors

Returns when the library unit is missing or duplicated.

#### BackupManifest::plugin_units

```rust
pub fn plugin_units(&self) -> Vec<&BackupUnit>
```

Plugin binding units.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Serialize`

### BackupOutcome

```rust
pub struct BackupOutcome {
    pub dir: PathBuf,
    pub manifest: BackupManifest,
}
```

Result of publishing a recovery point.

**Fields**

- `dir`: Repository root (`files_dir/backups`).
- `manifest`: Parsed manifest.

Implements: `Clone`, `Debug`

### BackupRequest

```rust
pub struct BackupRequest {
    pub files_dir: PathBuf,
    pub schema_state: SchemaState,
    pub reason: BackupReason,
    pub to_version: i64,
    pub include_plugin_databases: bool,
    pub consistent_backup_read: bool,
    pub backend_at_capture: String,
    pub max_result_rows: u32,
    pub max_result_bytes: u32,
    pub max_atomic_result_bytes: u32,
    pub plugin_units: Vec<PreparedPluginUnit>,
    pub adapter: Option<SharedAdapterBackupOps>,
    pub handles: Option<SharedAdapterUnitHandles>,
    pub in_process: bool,
}
```

Inputs for an automatic or CLI backup.

**Fields**

- `files_dir`: `$BOOKCLERK_FILES_DIR`.
- `schema_state`: Durable library schema state at capture. `SchemaState::Uninitialized` skips.
- `reason`: Operator vs pre-migrate.
- `to_version`: Version the upcoming migrate step will target (`0` for manual).
- `include_plugin_databases`: Include every registered plugin-owned database binding.
- `consistent_backup_read`: Guest advertised consistent backup read.
- `backend_at_capture`: Adapter id at capture (diagnostic; not used to branch restore).
- `max_result_rows`: Negotiated `maxResultRows` (clamped).
- `max_result_bytes`: Negotiated `maxResultBytes` for one SELECT page.
- `max_atomic_result_bytes`: Negotiated `maxAtomicResultBytes` (capture page budget is the min of both).
- `plugin_units`: Plugin sessions prepared by the host (must match the registry when inclusion is on).
- `adapter`: Library adapter hooks. `None` uses the in-process SDK (tests).
- `handles`: Adapter read-view / staged-unit handles. Set for every external
  adapter; `None` only for an in-process connection (tests), which
  captures and restores in one host transaction instead.
- `in_process`: True when leftover SQL is physically lowered on the opened connection.

Implements: `Clone`, `Debug`

### BackupUnit

```rust
pub struct BackupUnit {
    pub kind: DatabaseUnitKind,
    pub plugin_id: Option<String>,
    pub binding: Option<String>,
    pub backend_at_capture: String,
    pub sql_contract_version: u32,
    pub schema_object: String,
    pub identity_object: String,
    pub tables: Vec<BackupTable>,
    pub plugin_schema_namespace: Option<String>,
    pub plugin_schema_state: Option<String>,
    pub plugin_schema_checksum: Option<String>,
}
```

One logical database in a recovery point (library or plugin binding).

**Fields**

- `kind`: Library vs plugin binding.
- `plugin_id`: Plugin id when [`DatabaseUnitKind::PluginBinding`](#databaseunitkind).
- `binding`: Binding name when [`DatabaseUnitKind::PluginBinding`](#databaseunitkind).
- `backend_at_capture`: Adapter that captured this unit (diagnostic only; restore is cross-adapter).
- `sql_contract_version`: Bookclerk SQL grammar/ABI contract, not a library schema revision.
- `schema_object`: SHA-256 of the schema object.
- `identity_object`: SHA-256 of the identity object.
- `tables`: User-visible tables (not catalog/identity companions).
- `plugin_schema_namespace`: Plugin id when [`DatabaseUnitKind::PluginBinding`](#databaseunitkind) (owner identity).
- `plugin_schema_state`: [`crate::PluginMigrationHistory::display`](#pluginmigrationhistorydisplay) at capture (`history@{n}+{digest}`).
- `plugin_schema_checksum`: Digest of the complete ordered `(migration_id, checksum)` journal.

#### BackupUnit::restore_kind

```rust
pub fn restore_kind(&self) -> CanonicalRestoreKind
```

Restore companion kind for this unit.

#### BackupUnit::referenced_objects

```rust
pub fn referenced_objects(&self) -> BTreeSet<String>
```

Object digests this unit needs to restore.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### CanonicalDatabaseSchema

```rust
pub struct CanonicalDatabaseSchema {
    pub sql_contract_version: u32,
    pub tables: Vec<CanonicalTableSchema>,
    pub indexes: Vec<CreateIndexSchema>,
}
```

Admitted canonical schema used to export or restore one database unit.

**Fields**

- `sql_contract_version`: Bookclerk SQL grammar/ABI contract, not a library schema revision.
- `tables`: `CREATE TABLE` statements in FK-safe order after [`crate::sort_tables_by_foreign_keys`](#sort_tables_by_foreign_keys).
- `indexes`: `CREATE INDEX` statements (after tables).

#### CanonicalDatabaseSchema::schema_sql

```rust
pub fn schema_sql(&self) -> Vec<String>
```

Ordered canonical DDL (tables then indexes).

#### CanonicalDatabaseSchema::table_names

```rust
pub fn table_names(&self) -> Vec<String>
```

Folded user table names in CREATE order.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### CanonicalExportOpts

```rust
pub struct CanonicalExportOpts {
    pub consistent_backup_read: bool,
    pub skip_tables: BTreeSet<String>,
    pub max_result_rows: u32,
    pub max_result_bytes: u32,
    pub max_atomic_result_bytes: u32,
    pub chunk_target_bytes: usize,
    pub adapter: Option<SharedAdapterBackupOps>,
    pub handles: Option<SharedAdapterUnitHandles>,
    pub in_process: bool,
}
```

Options for a consistent canonical export.

**Fields**

- `consistent_backup_read`: Guest advertised `DbCapabilities::supports_consistent_backup_read`.
- `skip_tables`: Folded table names omitted from row capture (library `plugin_databases`).
- `max_result_rows`: Page size for `SELECT … LIMIT` (honors adapter `maxResultRows`).
- `max_result_bytes`: Encoded-byte budget for one SELECT page (`maxResultBytes`).
- `max_atomic_result_bytes`: Encoded-byte budget for one atomic reply (`maxAtomicResultBytes`).
- `chunk_target_bytes`: Uncompressed JSON target for one table-data chunk.
- `adapter`: Adapter snapshot/identity hooks. `None` uses the in-process SDK (tests).
- `handles`: Adapter read-view / staged-unit handles. Set for every external
  adapter; `None` only for an in-process connection (tests), which
  captures and restores in one host transaction instead.
- `in_process`: True when leftover SQL is physically lowered on the opened connection.

#### CanonicalExportOpts::from_caps

```rust
pub fn from_caps(caps: &DbCapabilities) -> Self
```

Page-size and result-byte limits from negotiated adapter capabilities.

#### CanonicalExportOpts::page_byte_budget

```rust
pub fn page_byte_budget(&self) -> usize
```

Effective encoded-byte budget for one capture SELECT page.

Implements: `Clone`, `Debug`, `Default`

### CanonicalRestoreOpts

```rust
pub struct CanonicalRestoreOpts {
    pub atomic_unit_restore: bool,
    pub max_binds: u32,
    pub max_payload_bytes: u32,
    pub max_request_bytes: u32,
    pub max_result_rows: u32,
    pub adapter: Option<SharedAdapterBackupOps>,
    pub handles: Option<SharedAdapterUnitHandles>,
    pub in_process: bool,
}
```

Negotiated limits for parameterized canonical restore.

**Fields**

- `atomic_unit_restore`: Guest advertised `atomicUnitRestore`.
- `max_binds`: Maximum bound parameters per INSERT (`maxBinds`).
- `max_payload_bytes`: Maximum UTF-8 bytes of SQL plus binds per statement (`maxPayloadBytes`).
- `max_request_bytes`: Maximum encoded bytes of one [`bookclerk_plugin_abi::ExecuteRequest`](../bookclerk_plugin_abi_sql/db_execute.md#executerequest).
- `max_result_rows`: Most rows one read may return (`maxResultRows`); restore pages its
  reads of the live database within it.
- `adapter`: Adapter restore hooks. `None` uses the in-process SDK (tests).
- `handles`: Adapter read-view / staged-unit handles. Set for every external
  adapter; `None` only for an in-process connection (tests), which
  captures and restores in one host transaction instead.
- `in_process`: True when leftover SQL is physically lowered on the opened connection.

#### CanonicalRestoreOpts::from_caps

```rust
pub fn from_caps(caps: &DbCapabilities) -> Result<Self>
```

Restore limits copied from negotiated adapter capabilities.

The versioning contract is checked with `require_schema_migrations`,
never inferred from SeaORM [`sea_orm::DbBackend`](https://docs.rs/sea_orm/latest/sea_orm/database/db_connection/type.DbBackend.html). Host policy requires
`schemaMigrations`.

##### Errors

Returns when `caps` is not a known versioning contract (`schemaMigrations`
missing).

Implements: `Clone`, `Debug`, `Default`

### CanonicalTableSchema

```rust
pub struct CanonicalTableSchema {
    pub create_sql: String,
    pub parsed: CreateTableSchema,
}
```

One admitted `CREATE TABLE` plus its parsed IR.

**Fields**

- `create_sql`: Original canonical SQL (no trailing semicolon).
- `parsed`: Parsed columns, constraints, and identity.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### IdentityHighWater

```rust
pub struct IdentityHighWater {
    pub column: String,
    pub last: i64,
}
```

Identity high-water for one generated column.

**Fields**

- `column`: Identity column name.
- `last`: Highest generated or stored value that must not be reused.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PreparedPluginUnit

```rust
pub struct PreparedPluginUnit {
    pub plugin_id: String,
    pub binding: String,
    pub backend_at_capture: String,
    pub db: DatabaseConnection,
    pub max_result_rows: u32,
    pub max_result_bytes: u32,
    pub max_atomic_result_bytes: u32,
    pub adapter: Option<SharedAdapterBackupOps>,
    pub handles: Option<SharedAdapterUnitHandles>,
}
```

Open plugin binding captured through the active adapter session.

**Fields**

- `plugin_id`: Owning plugin id.
- `binding`: Binding name.
- `backend_at_capture`: Adapter that produced this unit (diagnostic).
- `db`: SeaORM connection opened via the active adapter (not a native dump).
- `max_result_rows`: Negotiated `maxResultRows` for this binding session.
- `max_result_bytes`: Negotiated `maxResultBytes` for this binding session.
- `max_atomic_result_bytes`: Negotiated `maxAtomicResultBytes` for this binding session.
- `adapter`: Binding-scoped adapter hooks. `None` uses the in-process SDK (tests).
- `handles`: Adapter read-view / staged-unit handles. Set for every external
  adapter; `None` only for an in-process connection (tests), which
  captures and restores in one host transaction instead.

Implements: `Clone`, `Debug`

### RestorePlan

```rust
pub struct RestorePlan {
    pub manifest: BackupManifest,
    pub plugin_units: Vec<BackupUnit>,
}
```

Library restore result plus plugin units for the host to apply.

Plugin databases are restored separately after this returns. A failure
while restoring a later unit leaves earlier units replaced (no bundle-level
atomicity). Each unit still uses complete replacement semantics.

**Fields**

- `manifest`: Verified manifest.
- `plugin_units`: Plugin units to restore onto the target adapter.

Implements: `Clone`, `Debug`

### SchemaBackupOpts

```rust
pub struct SchemaBackupOpts {
    pub files_dir: PathBuf,
    pub include_plugin_databases: bool,
    pub consistent_backup_read: bool,
    pub backend_at_capture: String,
    pub max_result_rows: u32,
    pub max_result_bytes: u32,
    pub max_atomic_result_bytes: u32,
    pub plugin_units: Vec<PreparedPluginUnit>,
    pub adapter: Option<SharedAdapterBackupOps>,
    pub handles: Option<SharedAdapterUnitHandles>,
}
```

Optional in-place backup taken before applying ups or downs.

**Fields**

- `files_dir`: `$BOOKCLERK_FILES_DIR` root for `backups/`.
- `include_plugin_databases`: Include every registered plugin-owned database binding.
- `consistent_backup_read`: Guest advertised consistent backup read.
- `backend_at_capture`: Adapter id at capture (diagnostic).
- `max_result_rows`: Negotiated page size.
- `max_result_bytes`: Negotiated encoded SELECT-page budget.
- `max_atomic_result_bytes`: Negotiated encoded atomic-reply budget.
- `plugin_units`: Plugin sessions prepared by the host when inclusion is requested.
- `adapter`: Library adapter hooks. `None` uses the in-process SDK (tests).
- `handles`: Adapter read-view / staged-unit handles. Set for every external
  adapter; `None` only for an in-process connection (tests), which
  captures and restores in one host transaction instead.

Implements: `Clone`, `Debug`, `Default`

### UnitHandle

```rust
pub struct UnitHandle {
    pub conn: DatabaseConnection,
    pub ops: SharedAdapterBackupOps,
    pub control: Arc<dyn UnitHandleControl>,
    pub replaces_in_place: bool,
}
```

One open read view or staged unit.

**Fields**

- `conn`: Connection whose every statement runs on the handle.
- `ops`: Identity and constraint primitives bound to the handle.
- `control`: Commit (staged units) and release.
- `replaces_in_place`: Staged units: whether committing replaces the live unit under its
  existing identity (otherwise the commit names a new unit to rebind).

Implements: `Debug`

### ValidatedBackup

```rust
pub struct ValidatedBackup {
    pub manifest: BackupManifest,
    pub library: BackupUnit,
    pub plugin_units: Vec<BackupUnit>,
}
```

Recovery point whose objects, schema, and typed rows have been verified.

**Fields**

- `manifest`: Parsed, supported manifest.
- `library`: Library unit metadata (objects already verified in the repository).
- `plugin_units`: Plugin binding units (already verified).

Implements: `Clone`, `Debug`

### ConsumeCallId

```rust
pub struct ConsumeCallId(/* private */);
```

One request's identity for a consume-once op, reused by every retry of
that request and never shared between requests.

The HTTP handler mints one per request with [`ConsumeCallId::new`](#consumecallidnew) and
hands it to every attempt of the consume, so a lost reply replays the
stored receipt instead of reporting the state as already used, and two
requests racing for the same state or challenge get one payload between
them.

#### ConsumeCallId::new

```rust
pub fn new() -> Self
```

A fresh call id (a random UUID) for one request.

#### ConsumeCallId::as_str

```rust
pub fn as_str(&self) -> &str
```

The id as it appears inside the operation id.

Implements: `Clone`, `Debug`, `Default`, `Display`, `Eq`, `Hash`, `PartialEq`

### InProcessSqlite

```rust
pub struct InProcessSqlite {
    /* private fields */
}
```

Runs compiled named plans on a local SeaORM SQLite connection.

Implements: `Clone`, `Debug`, `NamedAtomicRunner`

### PluginMigrationHistory

```rust
pub struct PluginMigrationHistory {
    pub entries: Vec<PluginJournalEntry>,
}
```

Ordered durable plugin migration history.

**Fields**

- `entries`: Journal rows in ordinal order.

#### PluginMigrationHistory::digest

```rust
pub fn digest(&self) -> String
```

SHA-256 digest of the complete ordered `(migration_id, checksum)` list.

#### PluginMigrationHistory::len

```rust
pub fn len(&self) -> usize
```

Number of applied journal rows.

#### PluginMigrationHistory::is_empty

```rust
pub fn is_empty(&self) -> bool
```

True when no plugin migrations have been applied.

#### PluginMigrationHistory::display

```rust
pub fn display(&self) -> String
```

Operator-facing history label (`history@{n}+{digest}`).

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### PluginMigrationSequence

```rust
pub struct PluginMigrationSequence {
    pub migrations: Vec<ProvenPluginMigration>,
}
```

Proven, ordered plugin migration sequence.

**Fields**

- `migrations`: Registration-order migrations with checksums.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### ProvenPluginMigration

```rust
pub struct ProvenPluginMigration {
    pub id: String,
    pub operations: Vec<PluginMigrationOp>,
    pub checksum: String,
}
```

One proven registered migration.

**Fields**

- `id`: Opaque plugin-chosen identity.
- `operations`: Ordered operations.
- `checksum`: Deterministic checksum of `(id, classified ops)`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### NamedAtomicBackend

```rust
pub struct NamedAtomicBackend<R> {
    /* private fields */
}
```

An [`AtomicTxnBackend`](#atomictxnbackend) that compiles every named operation and hands the
plan to a [`NamedAtomicRunner`](#namedatomicrunner).

#### NamedAtomicBackend::on

```rust
pub fn on(db: DatabaseConnection) -> Self
```

The backend over `db`, an open and migrated library connection.

#### NamedAtomicBackend::new

```rust
pub fn new(runner: R) -> Self
```

Wraps `runner`.

Implements: `AtomicTxnBackend`, `Debug`

### SchemaWalk

```rust
pub struct SchemaWalk {
    pub from: i64,
    pub requested_to: i64,
    pub stopped_at: i64,
    pub ups: Vec<HostMigrationStep>,
    pub downs: Vec<HostMigrationStep>,
    pub blocked: bool,
}
```

Result of walking a host migration plan from one version to another.

**Fields**

- `from`: Database version before the walk.
- `requested_to`: Version the caller asked to reach.
- `stopped_at`: Version the walk can actually reach (may be higher than `requested_to`
  when an irreversible step blocks a downgrade).
- `ups`: Remaining `up` steps in order (empty when rolling back).
- `downs`: `down` steps newest-first (empty when upgrading).
- `blocked`: True when a missing `down` stopped a rollback short of `requested_to`.

#### SchemaWalk::is_noop

```rust
pub fn is_noop(&self) -> bool
```

True when no DDL remains to apply.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### SessionClientInfo

```rust
pub struct SessionClientInfo {
    pub user_agent: Option<String>,
    pub device_type: String,
    pub client_label: String,
}
```

Parsed client presentation for a session row.

**Fields**

- `user_agent`: Raw User-Agent (or synthetic `API` / empty).
- `device_type`: High-level device class: `desktop`, `mobile`, `tablet`, `api`, or `unknown`.
- `client_label`: Human label such as `Windows`, `macOS`, `Android`, `iPhone`, or `API`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### GuestReadRelay

```rust
pub struct GuestReadRelay {
    /* private fields */
}
```

Checks a read-only wrapped batch's frames and turns them into the
guest's frames (sans-IO: fed one decoded frame at a time).

#### GuestReadRelay::new

```rust
pub fn new(wrapped: ExecuteRequest, guest_hash: String, caps: DbCapabilities) -> Self
```

Starts checking the frames of `wrapped`, sent for a guest request
whose hash is `guest_hash`, against `caps`.

#### GuestReadRelay::is_finished

```rust
pub fn is_finished(&self) -> bool
```

True once the end frame went through.

#### GuestReadRelay::push

```rust
pub fn push(
    &mut self,
    frame: ExecuteStreamFrame,
) -> Result<Vec<RelayedFrame>, PluginError>
```

Checks one frame and returns what the guest receives for it
(nothing for a frame of the prior-receipt select).

##### Errors

The adapter's own error for an `Err` frame; `unavailable` for a
frame out of order, a missing echo, a wrong statement count or a
shape the request's selection forbids; `limit_exceeded` for a row or
cell cap; `conflict` for a prior receipt under another hash.

Implements: `Debug`

## Enums

### AcquireWriteGuard

```rust
pub enum AcquireWriteGuard {
    Plain,
    ReleaseUnstored { losing: Option<LosingCopy> },
}
```

Which edition state a [`DbAtomicParams::SetAcquireStatus`](#dbatomicparams) write may
replace, decided by the batch itself.

**Variants**

- `Plain`: Write under the holding rules alone: the writing holding must still
  hold the edition, and an edition another live holding acquired
  keeps its state.
- `ReleaseUnstored`: Release an acquired edition whose copies are gone: write (and
  publish) only while the edition is acquired by the writing holding
  and no destination other than `losing` holds a stored copy of it.
  
  A copy an acquire records after this write's read of the copies is
  seen by the batch, so the release never leaves a stored copy behind
  an edition that reads not acquired.
  - `losing`: The copy being lost, which does not count as stored while it is
    still the version that was read; `None` when every stored copy
    counts.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DbAtomicParams

```rust
pub enum DbAtomicParams {
    DeleteUser { user_id: i64 },
    SetUserStatus { user_id: i64, status: String },
    SetUserPasswordHash { user_id: i64, password_hash: Option<String> },
    SetUserRole { user_id: i64, role: String },
    RedeemClaimTicket { token_hash: String, session_hash: String, expires_at: String, user_agent: Option<String>, device_type: Option<String>, client_label: Option<String>, new_password_hash: Option<String>, password_fingerprint: Option<String> },
    TakeOidcRpState { state_hash: String },
    TakeWebauthnChallenge { challenge_id: String, kind: String },
    EnqueueJob { kind: String, payload_json: String, priority: i64, max_attempts: i64, max_pending: i64, run_after: Option<String> },
    ReserveJobTemp { job_id: String, path: String, reserved_bytes: i64, quota_bytes: i64 },
    ConfirmTotpEnrollment { user_id: i64, format: String, ciphertext: String, cipher_algorithm: Option<String>, cipher_nonce: Option<String>, kdf_algorithm: Option<String>, kdf_salt: Option<String>, kdf_m_cost: Option<i64>, kdf_t_cost: Option<i64>, kdf_p_cost: Option<i64>, created_at: String },
    DisableUserTotp { user_id: i64 },
    PublishDomainEvent { id: String, event_type: String, schema_version: i64, account_id: String, source: String, correlation_id: String, causation_id: String, dedup_key: String, payload: String, ordering_key: String, queue_name: String, content_type: String, deliver_after: String },
    SetAcquireStatus { holding_id: String, edition_id: String, status: String, storage_key: Option<String>, error_message: Option<String>, event_id: String, event_type: String, schema_version: i64, event_account_id: String, source: String, correlation_id: String, causation_id: String, dedup_key: String, payload: String, ordering_key: String, deliver_after: String, guard: AcquireWriteGuard },
    DispatchEventDeliveries { event_id: String, subscribers_json: String, mark_dispatched: bool },
    ClaimNextEventDelivery { owner: String, lease_secs: i64, plugin_ids_json: String, max_in_flight: i64 },
    LinkListing(Box<ListingLinkParams>),
    WriteCredits(Box<CreditBatchParams>),
}
```

Named atomic library operation compiled by the host into a generic plan.

**Variants**

- `DeleteUser`: Delete a first-party user and personal data (last-owner guarded).
  - `user_id`: `users.id` to delete.
- `SetUserStatus`: Set `users.status` (`active` / `disabled`; last-owner guarded).
  - `user_id`: `users.id` to update.
  - `status`: Canonical status string (`active` or `disabled`).
- `SetUserPasswordHash`: Set or clear the Argon2id password hash and bump `security_version`.
  - `user_id`: `users.id` to update.
  - `password_hash`: New hash, or `null` to clear.
- `SetUserRole`: Set `users.role` (last-owner guarded on demotion).
  - `user_id`: `users.id` to update.
  - `role`: Canonical role string (`owner` / `administrator` / `member`).
- `RedeemClaimTicket`: Consume a claim ticket, optionally set a first password, mint a session.
  - `token_hash`: SHA-256 hex digest of the claim ticket.
  - `session_hash`: SHA-256 hex digest of the new portal session token.
  - `expires_at`: RFC 3339 expiry for the minted session.
  - `user_agent`: Raw User-Agent captured at session mint.
  - `device_type`: Best-effort device class.
  - `client_label`: Best-effort OS / client label.
  - `new_password_hash`: Argon2id hash to set when the local user has none.
  - `password_fingerprint`: Domain-separated HMAC of the invite password for idempotency.
- `TakeOidcRpState`: Consume a one-time OIDC RP state (`DELETE` + expiry check).
  - `state_hash`: SHA-256 hex digest of the OAuth `state` parameter.
- `TakeWebauthnChallenge`: Consume a one-time WebAuthn challenge (`DELETE` + expiry check).
  - `challenge_id`: Public ceremony id returned to the browser.
  - `kind`: `register`, `login`, or `elevate`.
- `EnqueueJob`: Admit a durable job (dedup + pending cap + insert).
  - `kind`: Job kind wire string (`scan`, `acquire`, `listen_sync`, `integration_scan`).
  - `payload_json`: Versioned command envelope JSON.
  - `priority`: Higher values are claimed first.
  - `max_attempts`: Maximum claims before a failure is terminal.
  - `max_pending`: Global cap on pending+running rows.
  - `run_after`: Optional RFC 3339 delay before the job becomes claimable.
- `ReserveJobTemp`: Reserve scratch-quota bytes for one job path.
  - `job_id`: Owning job id.
  - `path`: Absolute filesystem path.
  - `reserved_bytes`: Bytes to reserve for this path.
  - `quota_bytes`: Global reserved-bytes cap.
- `ConfirmTotpEnrollment`: Promote a sealed TOTP secret to `primary` and set `users.totp_enabled`.
  - `user_id`: `users.id` to enroll.
  - `format`: Payload format (`sealed-v1`).
  - `ciphertext`: Sealed TOTP secret bytes (`b64:…`).
  - `cipher_algorithm`: Cipher algorithm identifier, if any.
  - `cipher_nonce`: AEAD nonce (`b64:…`), if any.
  - `kdf_algorithm`: Legacy KDF algorithm, if any.
  - `kdf_salt`: Legacy KDF salt (`b64:…`), if any.
  - `kdf_m_cost`: Legacy Argon2 memory cost in KiB, if any.
  - `kdf_t_cost`: Legacy Argon2 time cost, if any.
  - `kdf_p_cost`: Legacy Argon2 parallelism, if any.
  - `created_at`: RFC 3339 timestamp to store as `created_at` on the primary row.
- `DisableUserTotp`: Delete TOTP secrets and clear `users.totp_enabled`.
  - `user_id`: `users.id` to disable.
- `PublishDomainEvent`: Persist a domain event in the outbox (dedup on eventType+dedupKey).
  - `id`: Stable event id (UUID).
  - `event_type`: Event type (`book_acquired`).
  - `schema_version`: Payload schema version.
  - `account_id`: Tenant / account id.
  - `source`: Producer plugin id; empty when unknown.
  - `correlation_id`: Trace correlation id.
  - `causation_id`: Causing event or job id.
  - `dedup_key`: Unique with `eventType`.
  - `payload`: Bounded JSON payload.
  - `ordering_key`: FIFO key copied onto deliveries.
  - `queue_name`: Queue name; empty means the domain-event bus (`core.events`).
  - `content_type`: Body encoding (`json`, `text`, `bytes`); empty means `json`.
  - `deliver_after`: RFC 3339 earliest delivery time; empty means now.
- `SetAcquireStatus`: Write an edition's acquire state for the account holding that made
  the write, and publish its event in the same batch.
  - `holding_id`: The account holding (`holdings.id`) that wrote the state; every
    statement is gated on it still holding `edition_id`.
  - `edition_id`: The edition whose `edition_acquisitions` row is written.
  - `status`: Acquire status string (`acquired`, `downloading`, …).
  - `storage_key`: Object-storage key for the primary audio artifact.
  - `error_message`: Optional failure message.
  - `event_id`: Event id when publishing; empty skips the outbox insert.
  - `event_type`: Event type when publishing (`book_acquired`).
  - `schema_version`: Payload schema version.
  - `event_account_id`: Tenant / account id on the event.
  - `source`: Producer plugin id; empty when unknown.
  - `correlation_id`: Trace correlation id.
  - `causation_id`: Causing event or job id.
  - `dedup_key`: Unique with `eventType`.
  - `payload`: Bounded JSON payload.
  - `ordering_key`: FIFO key copied onto deliveries.
  - `deliver_after`: RFC 3339 earliest delivery time of the event (the spec's
    delay); empty means now.
  - `guard`: Which edition state the write may replace; a plain write by
    default.
- `DispatchEventDeliveries`: Create per-subscriber deliveries and mark the event dispatched.
  - `event_id`: Parent event id.
  - `subscribers_json`: JSON array of `{ "pluginId": "…" }` subscriber snapshots.
  - `mark_dispatched`: When true, this page is the last snapshot and may mark the parent dispatched.
- `ClaimNextEventDelivery`: Claim the next ready event delivery for `owner`.
  - `owner`: Worker id stored as `lease_owner`.
  - `lease_secs`: Lease length in seconds.
  - `plugin_ids_json`: JSON array of plugin ids this worker can execute (`[]` claims nothing).
  - `max_in_flight`: Library-wide max `running` deliveries per `(plugin_id, resource_class)`.
- `LinkListing`: Write one resolved store listing: new work, expression and edition,
  identifiers, the listing, its holding, conflicts and events.
  
  Answers `retry` when another writer stored the listing or claimed a
  strong identifier first.
- `WriteCredits`: Write contributors, credits, series and series entries (idempotent).

#### DbAtomicParams::op_name

```rust
pub fn op_name(&self) -> &'static str
```

The operation's name as its `op` tag spells it, for logs: a fixed
word that carries none of the operation's values.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### CanonicalObject

```rust
pub enum CanonicalObject {
    Schema { sql_contract_version: u32, statements: Vec<String> },
    TableChunk { table: String, columns: Vec<String>, rows: Vec<Vec<DbValue>> },
    Identity { entries: BTreeMap<String, IdentityHighWater> },
}
```

One immutable canonical object (hashed before compression).

**Variants**

- `Schema`: Admitted `CREATE TABLE` / `CREATE INDEX` in restore order.
  - `sql_contract_version`: Bookclerk SQL grammar/ABI contract.
  - `statements`: Canonical statements (tables in FK-safe order, then indexes).
- `TableChunk`: Bounded table rows in canonical order.
  - `table`: Folded table name.
  - `columns`: Column names in CREATE declaration order.
  - `rows`: Row-major `DbValue` cells.
- `Identity`: Identity high-water for generated columns.
  - `entries`: Folded table name → high-water.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### BackupReason

```rust
pub enum BackupReason {
    Manual,
    PreMigrate,
}
```

Why a backup was written.

**Variants**

- `Manual`: Operator-created (`bookclerk db backup create`). Never pruned automatically.
- `PreMigrate`: Written immediately before a frozen schema walk.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### BackupResolve

```rust
pub enum BackupResolve {
    Id(String),
    Archive(PathBuf),
}
```

How [`resolve_backup_spec`](#resolve_backup_spec) located a recovery point.

**Variants**

- `Id`: Catalog id under `backups/manifests/`.
- `Archive`: `.tar.gz` archive of one recovery point.

Implements: `Clone`, `Debug`

### CanonicalRestoreKind

```rust
pub enum CanonicalRestoreKind {
    Library,
    PluginBinding,
}
```

How restore applies DDL companions.

**Variants**

- `Library`: Host library: Postgres identity companions only (no plugin catalog).
- `PluginBinding`: Plugin binding: catalog + Postgres identity companions.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### DatabaseUnitKind

```rust
pub enum DatabaseUnitKind {
    Library,
    PluginBinding,
}
```

Logical kind of one database unit in a recovery point.

**Variants**

- `Library`: Host library database.
- `PluginBinding`: Plugin-owned binding (`plugin_id` + `binding`).

Implements: `Clone`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### RelayedFrame

```rust
pub enum RelayedFrame {
    Head { operation_id: String, statement_count: u32 },
    Statement { index: u32, columns: Vec<DbColumn>, rows_affected: u64 },
    Rows(Vec<DbRow>),
    End(DbTiming),
}
```

One frame for the guest, after [`GuestReadRelay::push`](#guestreadrelaypush) checked it.

**Variants**

- `Head`: The head, with the guest's own statement count.
  - `operation_id`: Echo of the guest's `operationId`.
  - `statement_count`: Guest statements that follow.
- `Statement`: A guest statement opens.
  - `index`: Guest statement index (the wrapper's index less its prefix).
  - `columns`: Result columns.
  - `rows_affected`: Rows changed (always `0` for a read).
- `Rows`: Rows of the open guest statement.
- `End`: The read ended.

Implements: `Clone`, `Debug`, `PartialEq`

## Functions

### migrate_library_backend

```rust
pub async fn migrate_library_backend(
    source: &LibraryStore,
    dest: &LibraryStore,
    opts: &BackendMigrateOptions,
) -> Result<BackendMigrateSummary>
```

Preview a copy between the supplied stores.

#### Errors

Returns an error for a write request because opening two stores does not
exclude other writers. A preview can fail while counting the source.

### preview_backend_migration

```rust
pub async fn preview_backend_migration(
    source: &DatabaseConnection,
) -> Result<BackendMigrateSummary>
```

Counts the rows a backend copy would read, without opening the destination.

#### Errors

Returns a database error if a source table cannot be counted.

### restore_backup_unit

```rust
pub async fn restore_backup_unit(
    db: &DatabaseConnection,
    repo: &BackupRepository,
    unit: &BackupUnit,
    kind: CanonicalRestoreKind,
    opts: &CanonicalRestoreOpts,
    preserve_plugin_registry: bool,
) -> Result<()>
```

Destructively replaces one logical database with `unit`. Never merges.

Verifies every referenced object before the first `DROP`. Plugin restore
rebuilds catalog companions from admitted SQL. It does not run plugin-owned
migrations. When `preserve_plugin_registry` is true, library restore does
not drop or replay `plugin_databases` (environment-local placement).
Row inserts are parameterized canonical Bookclerk SQL (`?` + typed
`DbValue` binds); adapters lower placeholders at the execute edge.
SQLite restore defers foreign keys on the restore transaction and runs
`PRAGMA foreign_key_check` before commit. It never toggles
`PRAGMA foreign_keys` on the pool connection.

#### Errors

Returns when validation fails, the adapter cannot provide complete unit
replacement, a bind/payload/request budget is exceeded, or DDL/DML cannot
be applied.

### library_ddl_for_schema_state

```rust
pub fn library_ddl_for_schema_state(state: &SchemaState) -> Result<String>
```

Library DDL that matches `state`, not necessarily this binary's latest pack.

#### Errors

Returns when the database is uninitialized, checksums do not match, or a
frozen version is unknown to this binary.

### sort_tables_by_foreign_keys

```rust
pub fn sort_tables_by_foreign_keys(
    tables: Vec<CanonicalTableSchema>,
) -> Result<Vec<CanonicalTableSchema>>
```

FK-safe table order (parents before children). Cycles fail closed.

Column-level `REFERENCES` and table-level `FOREIGN KEY` both count.
Self-references are ignored. References to tables outside this schema
are ignored. Ready nodes keep original declaration order so a child named
`a_child` that references `z_parent` still waits for the parent.

#### Errors

Returns when the FK graph contains a cycle.

### verify_recovery_point

```rust
pub fn verify_recovery_point(repo: &BackupRepository, id: &str) -> Result<ValidatedBackup>
```

Parses the manifest, rejects unsupported formats, and verifies every
referenced object **before** the caller starts a destructive restore.

#### Errors

Returns when the manifest is malformed, an object is missing/corrupt, schema
is not fully admitted, or typed cells violate the contract.

### admit_canonical_schema

```rust
pub fn admit_canonical_schema(
    sql_contract_version: u32,
    sql: &str,
) -> Result<CanonicalDatabaseSchema>
```

Parses and fully admits a diagnostic/imported canonical SQL script.

Production capture, checksum, apply, and restore paths use already-separated
statement lists ([`admit_canonical_statements`](#admit_canonical_statements)). This helper exists for
tests and imported scripts that still arrive as one packable string.

#### Errors

Returns when the packer rejects `sql` or any statement is not admitted.

### admit_canonical_statements

```rust
pub fn admit_canonical_statements(
    sql_contract_version: u32,
    statements: &[&str],
) -> Result<CanonicalDatabaseSchema>
```

Admits already-separated canonical `CREATE TABLE` / `CREATE INDEX` statements.

#### Errors

Returns when any statement is not admitted Bookclerk SQL.

### apply_admitted_sql

```rust
pub async fn apply_admitted_sql(
    db: &DatabaseConnection,
    statements: &[&str],
    kind: CanonicalRestoreKind,
) -> Result<()>
```

Applies admitted canonical DDL plus binding companions (tests / bootstrap).

#### Errors

Returns when a statement fails.

### archive_backup

```rust
pub fn archive_backup(files_dir: &Path, id: &str, dest: &Path) -> Result<()>
```

Packages one recovery point (manifest + referenced objects) as `.tar.gz`.

#### Errors

Returns when the destination cannot be written or objects are missing.

### backup_library

```rust
pub async fn backup_library(
    db: &DatabaseConnection,
    req: &BackupRequest,
) -> Result<Option<BackupOutcome>>
```

Writes a crash-safe recovery point under `files_dir/backups/`.

Skips only `SchemaState::Uninitialized`. The manifest is published only
after every referenced object exists. Pre-migrate backups prune older
automatic recovery points and garbage-collect unreferenced objects.
Manual backups are never auto-pruned.

#### Errors

Returns when the files dir cannot be written, capture fails, or a requested
plugin binding is missing from [`BackupRequest::plugin_units`](#backuprequest).

### extract_backup_archive

```rust
pub fn extract_backup_archive(archive: &Path, dest: &Path) -> Result<()>
```

Extracts a `.tar.gz` recovery-point archive into `dest` (a backups root).

Expansion is bounded by entry count, per-entry size, total expanded bytes,
and gzip-decoded tar stream size so a small archive cannot fill the disk.

#### Errors

Returns when the archive is missing, malformed, a path escapes `dest`, or
an extract budget would be exceeded.

### filter_library_pack_ddl

```rust
pub fn filter_library_pack_ddl(sql: &str) -> Result<String>
```

Library migration packs may include seed `INSERT`s. Those are table data
(captured from rows), not schema objects. This keeps admitted
`CREATE TABLE` / `CREATE INDEX` and skips seed DML. Any other statement
fails closed.

#### Errors

Returns when a non-empty statement is neither admitted DDL nor seed DML.

### library_canonical_schema

```rust
pub fn library_canonical_schema() -> Result<CanonicalDatabaseSchema>
```

Admitted library schema for this binary's current pack (frozen ups + unreleased).

#### Errors

Returns when current canonical SQL is not fully admitted.

### library_canonical_schema_for_state

```rust
pub fn library_canonical_schema_for_state(
    state: &SchemaState,
) -> Result<CanonicalDatabaseSchema>
```

Admitted library schema for `state`.

#### Errors

Returns when DDL cannot be resolved or is not fully admitted.

### list_backups

```rust
pub fn list_backups(files_dir: &Path) -> Result<Vec<BackupListEntry>>
```

Lists published recovery points oldest-first.

#### Errors

Returns when the repository cannot be opened.

### plugin_canonical_schema_from_ddl_catalog

```rust
pub async fn plugin_canonical_schema_from_ddl_catalog(
    db: &DatabaseConnection,
) -> Result<CanonicalDatabaseSchema>
```

Rebuilds plugin schema from durable `bookclerk_sql_ddl` on an open connection.

#### Errors

Returns when the DDL catalog is missing, incomplete, or malformed.

### prune_automatic_backups

```rust
pub fn prune_automatic_backups(files_dir: &Path) -> Result<usize>
```

Deletes oldest automatic pre-migrate recovery points. Never deletes `manual`.

#### Errors

Returns when a manifest cannot be unlinked.

### resolve_backup_spec

```rust
pub fn resolve_backup_spec(files_dir: &Path, spec: &str) -> Result<BackupResolve>
```

Resolves a recovery-point id, timestamp prefix, or archive path.

#### Errors

Returns when no complete backup matches or the spec is ambiguous.

### restore_backup

```rust
pub async fn restore_backup(
    db: &DatabaseConnection,
    files_dir: &Path,
    id: &str,
    opts: &CanonicalRestoreOpts,
) -> Result<RestorePlan>
```

Restores the library unit after verifying **all** objects and units.

Plugin units are returned for the host/CLI to restore onto the target
adapter. Restore replaces Bookclerk-visible schema for the library unit
and does not merge or auto-migrate. Plugin-owned migrations are not run.

The library `plugin_databases` registry is preserved when the recovery
point carries no plugin units (including `--include-plugin-databases` with
an empty registry at capture). When plugin units are present, library
restore clears the registry so leftover bindings cannot outlive the
captured set; the host/CLI rebinds while restoring those units.

#### Errors

Returns when the backup is unsupported, an object is missing/corrupt, or
library replace fails. Destructive SQL starts only after complete preflight.

### restore_backup_in_repo

```rust
pub async fn restore_backup_in_repo(
    db: &DatabaseConnection,
    repo: &BackupRepository,
    id: &str,
    opts: &CanonicalRestoreOpts,
) -> Result<RestorePlan>
```

Restores from an already-open repository (extracted archives).

Target `crate::SchemaState` is read from the canonical
`bookclerk_schema_migrations` rows. This function never infers a
versioning contract from [`sea_orm::DbBackend`](https://docs.rs/sea_orm/latest/sea_orm/database/db_connection/type.DbBackend.html).

#### Errors

Same as [`restore_backup`](#restore_backup).

### apply_binding_bootstrap

```rust
pub async fn apply_binding_bootstrap(db: &DatabaseConnection) -> Result<()>
```

Applies host-owned binding bootstrap when the binding is uninitialized.

Matching `SchemaState::Unreleased` is a no-op. Restore that rewrites
`bookclerk_schema_migrations` as ordinary rows will take this no-op path and will not
re-run plugin-owned DDL.

#### Errors

Returns when schema apply or the binding state machine fails closed.

### binding_bootstrap_plan

```rust
pub fn binding_bootstrap_plan(state: &SchemaState) -> Result<Option<Vec<String>>>
```

Statements to apply for `state`, or `None` when the binding already matches.

#### Errors

Returns when `state` is a checksum/base mismatch or an unexpected frozen
binding (this binary has no frozen binding plan).

### db_atomic_operation_id

```rust
pub fn db_atomic_operation_id(op: &DbAtomicParams) -> String
```

Caller-owned idempotency key for an atomic attempt.

Claim redeem includes the session hash; callers must derive that session
from the ticket plus browser nonce (see
[`crate::derive_claim_session_token`](../bookclerk_secrets/token_hash.md#derive_claim_session_token)) so a new HTTP request after a lost
reply reuses this id. Consume-once ops key on their [`ConsumeCallId`](#consumecallid)
instead (see [`db_consume_operation_id`](#db_consume_operation_id)); called here they, like every
other op, mint a UUID for this attempt and never replay.

### db_atomic_request_hash

```rust
pub fn db_atomic_request_hash(op: &DbAtomicParams) -> Result<String>
```

SHA-256 hex digest of the idempotency-relevant fields of `op`.

Claim redeem omits `expires_at`, client metadata, and the randomized Argon2
`new_password_hash`. Idempotency uses `password_fingerprint` (HMAC of the
plaintext password) so a retry with a fresh Argon2 salt still matches.

#### Errors

Returns an error when the operation fails.

### db_consume_operation_id

```rust
pub fn db_consume_operation_id(op: &DbAtomicParams, call: &ConsumeCallId) -> String
```

Idempotency key of a consume-once op (`takeOidcRpState`,
`takeWebauthnChallenge`) for one request.

The key joins the consumed row's identity with the request's
[`ConsumeCallId`]: a retry of the same request resumes the receipt and
gets the payload again, while an independent request that consumes the
same state or challenge runs the plan afresh and finds it gone. Any other
op falls back to [`db_atomic_operation_id`](#db_atomic_operation_id).

### execute_db_atomic

```rust
pub async fn execute_db_atomic(
    db: &DatabaseConnection,
    compiled: CompiledAtomic,
) -> Result<DbAtomicResult>
```

Runs a compiled named atomic as one native SQL transaction.

#### Errors

Returns `LibraryError` for engine failures. Application outcomes
(`lastOwner`, `empty`, …) are returned as [`DbAtomicResult`](#dbatomicresult), not errors.

### execute_named_atomic

```rust
pub async fn execute_named_atomic(
    db: &DatabaseConnection,
    operation_id: &str,
    params: &DbAtomicParams,
) -> Result<DbAtomicResult>
```

Compiles `params` and runs the plan as one native SQL transaction.

#### Errors

Returns `LibraryError` for engine failures or invalid named operations.

### apply_plugin_migrations

```rust
pub async fn apply_plugin_migrations(
    db: &DatabaseConnection,
    registered: &PluginMigrationSequence,
    max_statements: u32,
) -> Result<PluginMigrationHistory>
```

Applies the pending registered suffix. Idempotent when history already matches.

Outer loop walks durable history (exact-prefix). Each pending migration is
one short atomic unit: serialization-slot mutation + plugin operations +
journal append, with a bounded inner retry loop that does **not** consume
later migration capacity. There is no lock held across those independent
transactions. Concurrent hosts re-read durable history before applying;
uniqueness / conflict / an ambiguous reply causes another journal read.
Matching `(id, checksum)` at the expected ordinal is success.
Contradictory history fails closed.

#### Errors

Returns when prefix verification fails, a pending migration's apply batch
(its operations plus the two slot statements and the journal insert)
exceeds `max_statements` (`0` sets no cap), apply exhausts retries, or
the journal is contradictory.

### history_from_execute_reply

```rust
pub fn history_from_execute_reply(reply: &ExecuteReply) -> Result<PluginMigrationHistory>
```

Parses journal rows from a typed select reply.

#### Errors

Returns when row shape or ordinals are invalid.

### load_plugin_migration_history

```rust
pub async fn load_plugin_migration_history(
    db: &DatabaseConnection,
) -> Result<PluginMigrationHistory>
```

Reads the host-private plugin migration journal.

#### Errors

Returns when the journal cannot be read or ordinals are not contiguous.

### next_pending_plugin_migration

```rust
pub fn next_pending_plugin_migration<'a>(
    history: &PluginMigrationHistory,
    registered: &'a PluginMigrationSequence,
) -> Result<Option<(usize, &'a ProvenPluginMigration)>>
```

Next registered migration after a verified durable prefix, if any.

Uses [`require_history_prefix`](#require_history_prefix) then indexes `registered[history.len()]`
rather than rebuilding the pending suffix vector.

#### Errors

Returns [`require_history_prefix`](#require_history_prefix) errors.

### plugin_apply_statements

```rust
pub fn plugin_apply_statements(
    ordinal: i64,
    migration: &ProvenPluginMigration,
) -> Vec<String>
```

One atomic apply unit: serialization slot, registered ops, host journal append.

### plugin_binding_type_env

```rust
pub fn plugin_binding_type_env(
    registered: &PluginMigrationSequence,
    applied: usize,
) -> SqlTypeEnv
```

Binding catalog after host bootstrap plus schema ops from the first `applied`
registered migrations.

Plugin apply stamps journal DML and suffix data ops against this evolving
environment. `applied` is the durable prefix length (host-private ordinal
count), not a plugin version.

### plugin_history_session_matches

```rust
pub fn plugin_history_session_matches(
    expected_digest: &str,
    observed: &PluginMigrationHistory,
) -> Result<()>
```

True when a binding session's captured history digest still matches durable history.

#### Errors

Returns when the digest differs (peer advanced or rewritten history).

### plugin_journal_has_entry

```rust
pub fn plugin_journal_has_entry(
    history: &PluginMigrationHistory,
    ordinal: i64,
    id: &str,
    checksum: &str,
) -> bool
```

True when `history` already contains this `(ordinal, id, checksum)` row.

### plugin_journal_select_request

```rust
pub fn plugin_journal_select_request(
    operation_id: impl Into<String>,
    deadline_unix_ms: u64,
) -> ExecuteRequest
```

Typed SELECT used by RPC hosts to read the plugin migration journal.

### prove_plugin_migration_sequence

```rust
pub fn prove_plugin_migration_sequence(
    migrations: Vec<PluginMigration>,
) -> Result<PluginMigrationSequence>
```

Proves a complete registration with one evolving [`SqlTypeEnv`](../bookclerk_plugin_abi_sql/sql_types.md#sqltypeenv).

Schema operations update the environment. Data operations typecheck against
the current environment. The environment is not reset between migrations.

#### Errors

Returns when resource limits are exceeded, an id is invalid, ids repeat,
an operation is empty/malformed, or BookclerkSQL proof fails.
Transport/resource validation is
[`bookclerk_plugin_abi::require_plugin_migration_registration`](../bookclerk_plugin_abi/README.md#require_plugin_migration_registration);
this function is the authoritative semantic proof afterward.

### require_history_prefix

```rust
pub fn require_history_prefix(
    history: &PluginMigrationHistory,
    registered: &PluginMigrationSequence,
) -> Result<()>
```

Fail closed unless durable history is an exact prefix of `registered`.

#### Errors

Returns when an applied id/checksum/order does not match, or durable history
is longer than the current registration (older/incompatible plugin).

### sql_string_literal

```rust
pub fn sql_string_literal(value: &str) -> String
```

SQL string literal with `'` doubled.

### plan_schema_walk

```rust
pub fn plan_schema_walk(
    plan: &[HostMigrationStep],
    from: i64,
    to: i64,
) -> Result<SchemaWalk>
```

Plans ups or downs from `from` toward `to` using `plan`.

Downgrades walk newest-first and stop at the last reversible version when
the next step has `down: None`. Versions newer than the compiled plan
cannot be reversed by this binary. Versions older than the first frozen
step in `plan` (except empty `from == 0`) cannot be upgraded by this
binary. An empty plan means no frozen schema versions exist.

#### Errors

Returns `LibraryError::Schema` when `to` is below zero, `from` is ahead
of every compiled step (unknown newer schema), or `from` is below the
plan's first retained frozen version.

### plan_schema_walk_from_state

```rust
pub fn plan_schema_walk_from_state(
    plan: &[HostMigrationStep],
    state: &SchemaState,
    to: i64,
) -> Result<SchemaWalk>
```

Plans a frozen walk from an explicit `SchemaState`.

`SchemaState::Unreleased` is never treated as empty `from == 0`. A future
freeze must not apply version-1 ups on top of an unreleased development
database — recreate (`cargo reset --yes`) unless a later explicit promote
path is added.

#### Errors

Returns `LibraryError::Schema` when an unreleased database is asked to
become a frozen revision, or when [`plan_schema_walk`](#plan_schema_walk) fails.

### classify_session_client

```rust
pub fn classify_session_client(
    user_agent: Option<&str>,
    is_api: bool,
) -> SessionClientInfo
```

Classify a User-Agent (or missing UA for API/bearer clients).

#### Arguments

* `user_agent` - Optional `User-Agent` header value.
* `is_api` - When true (no browser UA / bearer-style client), label as API.

#### Panics

Panics when an internal invariant does not hold.

### check_guest_read_reply

```rust
pub fn check_guest_read_reply(
    wrapped: &ExecuteRequest,
    guest: &ExecuteRequest,
    reply: ExecuteReply,
    caps: &DbCapabilities,
) -> Result<ExecuteReply, PluginError>
```

What the inline path makes of a whole `reply` to `wrapped`, the
receipt-wrapped form of the read `guest`: validated against the wrapped
request and `caps`, then unwrapped to the guest's statements. A
[`GuestReadRelay`](#guestreadrelay) fed the same reply's frames agrees with it.

#### Errors

As [`super::execute_guest_atomic_with`](sql_plan/README.md#execute_guest_atomic_with) after its executor returns.

### compile_claim_event_delivery

```rust
pub fn compile_claim_event_delivery(
    operation_id: &str,
    delivery_id: &str,
    owner: &str,
    lease_secs: i64,
    plugin_id: &str,
    resource_class: &str,
    max_in_flight: i64,
    now: &str,
) -> Result<CompiledAtomic, DbErr>
```

Compiles a host-side CAS claim for one pending `event_deliveries` row.

#### Errors

Returns `DbErr::Custom` when wrapping the plan fails.

### compile_named_request

```rust
pub fn compile_named_request(
    operation_id: &str,
    params: &DbAtomicParams,
    now: &str,
) -> Result<CompiledAtomic, DbErr>
```

Compiles a named atomic request into canonical Bookclerk SQL.

Adapters lower placeholders and functions at execute time.

#### Errors

Returns `DbErr::Custom` when the named operation is missing or invalid.

### execute_guest_streamed_with

```rust
pub async fn execute_guest_streamed_with<F, Fut>(
    req: ExecuteRequest,
    caps: &DbCapabilities,
    policy: &GuestSqlPolicy,
    open: F,
) -> Result<ExecuteStream, PluginError>
where
    F: FnOnce(AdapterExecuteRequest) -> Fut,
    Fut: Future<Output = Result<ExecuteFrames, PluginError>>,
```

Answers a guest's `executeStreamed`: authorizes and wraps `req` as
[`super::execute_guest_atomic_with`](sql_plan/README.md#execute_guest_atomic_with) does, opens the adapter's stream
with `open`, and relays a read as it arrives.

`caps` are the streamed caps (`DbCapabilities::streamed`). A
read-only batch is answered at once with a stream fed by a task that
checks each frame ([`GuestReadRelay`](#guestreadrelay)); the guest reading it slowly
slows the adapter, and dropping it drops the adapter's stream. A batch
that writes is read whole, validated and unwrapped first.

#### Errors

As [`super::execute_guest_atomic_with`](sql_plan/README.md#execute_guest_atomic_with) before the stream opens; a read's
later failures arrive as the stream's `Err` frame.

### expired_receipt_prune

```rust
pub fn expired_receipt_prune(now: DateTime<Utc>, limit: u32) -> TypedDbStatement
```

One bounded receipt-expiry statement: removes up to `limit` receipts
whose replay window closed before `now`, oldest first.

An unresolved receipt (a `claimed` or `applied` guest claim that never
stored its reply) is kept past expiry: it is the only record that the
operation's writes may have committed, so it keeps answering retries
until it is resolved. Maintenance runs this on the library and on each
plugin database binding (both hold the same `bookclerk_receipts`
table); ordinary batches never do.

### interpret_typed_exec

```rust
pub fn interpret_typed_exec(
    compiled: &CompiledAtomic,
    reply: &ExecuteReply,
    expected_hash: &str,
) -> DbAtomicResult
```

Maps a typed [`ExecuteReply`](../bookclerk_plugin_abi_sql/db_execute.md#executereply) onto a host [`DbAtomicResult`](#dbatomicresult).

### validate_execute_reply

```rust
pub fn validate_execute_reply(
    req: &ExecuteRequest,
    reply: &ExecuteReply,
    caps: &DbCapabilities,
) -> Result<()>
```

Rejects a guest [`ExecuteReply`](../bookclerk_plugin_abi_sql/db_execute.md#executereply) that does not echo the sent request or
exceeds negotiated caps.

A mismatch after the guest reports success is treated as
`LibraryError::Unavailable` so callers retry the same `operationId`
rather than interpreting a truncated or mismatched envelope.

#### Errors

Returns `LibraryError::Unavailable` when the echo, statement count or
result selection shape does not match the request, and
`LibraryError::LimitExceeded` when a statement result or the whole
reply exceeds a negotiated cap (`maxResultRows`, `maxCellBytes`,
`maxResultBytes`, `maxAtomicResultBytes`). A reply read as a stream is
validated with [`validate_streamed_execute_reply`](#validate_streamed_execute_reply) instead.

### validate_streamed_execute_reply

```rust
pub fn validate_streamed_execute_reply(
    req: &ExecuteRequest,
    reply: &ExecuteReply,
    caps: &DbCapabilities,
) -> Result<()>
```

[`validate_execute_reply`](#validate_execute_reply) for a reply reassembled from
`executeStreamed` frames.

`caps` are the streamed caps (`DbCapabilities::streamed`), so the
byte budgets are the streamed budget and an exceeded one is reported
as `maxStreamedResultBytes` whatever its size, which keeps a caller
from retrying the same read in inline pieces.

#### Errors

As [`validate_execute_reply`](#validate_execute_reply).

### apply_merged_sources

```rust
pub fn apply_merged_sources(row: &mut TitleRequestRecord)
```

Apply merged bib / editions / hints onto a wishlist row from its source snapshots.

Updates `row` in place from `row.sources`, clearing merged fields when no
sources remain.

#### Arguments

* `row` - Wishlist title-request record whose `sources` snapshots are merged.

### pick_better_description

```rust
pub fn pick_better_description(a: Option<&str>, b: Option<&str>) -> Option<String>
```

Prefer HTML blurbs over plain text; otherwise the longer string wins.

#### Arguments

* `a` - First candidate description (may be HTML or plain).
* `b` - Second candidate description.

#### Returns

The richer non-empty description, or `None` when both are empty.

## Type aliases

### SharedAdapterUnitHandles

```rust
pub type SharedAdapterUnitHandles = Arc<dyn AdapterUnitHandles>;
```

Shared handle stored on backup and restore options.

### SharedUnitRebind

```rust
pub type SharedUnitRebind = Arc<dyn UnitRebind>;
```

Shared rebind stored on unit handles.

### InProcessSqliteAtomic

```rust
pub type InProcessSqliteAtomic = NamedAtomicBackend<InProcessSqlite>;
```

The [`crate::AtomicTxnBackend`](#atomictxnbackend) over a local SQLite connection.

## Constants

### LEFT_BEHIND_TABLES

```rust
pub const LEFT_BEHIND_TABLES: &[(&str, &str)] = _;
```

Tables the copy leaves behind on purpose, each with the reason.

Every other table of the library schema is copied; a test checks that
the two lists together cover the schema.

### MIGRATION_REQUIRES_EXCLUSIVITY

```rust
pub const MIGRATION_REQUIRES_EXCLUSIVITY: &str = "database migration requires exclusive access to every writer through copy, verification and cutover; the configured adapters cannot establish that guarantee";
```

Explains why a data-copy request cannot safely start on today's adapters.

### CHUNK_TARGET_UNCOMPRESSED_BYTES

```rust
pub const CHUNK_TARGET_UNCOMPRESSED_BYTES: usize = _;
```

Target uncompressed JSON size for one table-data chunk.

256 KiB sits in a 128–512 KiB band: large enough to avoid pathological
per-object overhead on typical catalog rows, small enough for a small-VPS
working set and for `maxResultBytes` paging. A single row larger than the
target still occupies its own chunk.

### BACKUPS_DIR

```rust
pub const BACKUPS_DIR: &str = "backups";
```

Subdirectory of `$BOOKCLERK_FILES_DIR` holding the backup repository.

### BACKUP_FORMAT_VERSION

```rust
pub const BACKUP_FORMAT_VERSION: u32 = 1;
```

Manifest format written by this binary.

### BACKUP_RETENTION

```rust
pub const BACKUP_RETENTION: usize = 5;
```

Automatic `pre-migrate` recovery points retained after prune.

### LIBRARY_SKIP_TABLES

```rust
pub const LIBRARY_SKIP_TABLES: &[&str] = _;
```

Library registry rows are environment-local (`unit_ref` is not portable).

### BOOKCLERK_SCHEMA_NAMESPACE

```rust
pub const BOOKCLERK_SCHEMA_NAMESPACE: &str = "bookclerk";
```

Ledger namespace for host library schema and Bookclerk-owned binding bootstrap.

### MAX_PLUGIN_MIGRATION_APPLY_ATTEMPTS

```rust
pub const MAX_PLUGIN_MIGRATION_APPLY_ATTEMPTS: usize = 8;
```

Bounded retries for **one** expected plugin migration apply unit.

Independent of how many migrations are registered. A fresh binding may
apply the complete registration; this only caps retries of a single
expected `(ordinal, id, checksum)` while durable history is unchanged.

### RECEIPT_PRUNE_BATCH

```rust
pub const RECEIPT_PRUNE_BATCH: u32 = 500;
```

Most receipts one [`expired_receipt_prune`](#expired_receipt_prune) statement removes.

Maintenance runs the statement again while a pass still finds a full
batch, so a backlog drains in bounded steps instead of one long write.

### RECEIPT_REPLAY_HOURS

```rust
pub const RECEIPT_REPLAY_HOURS: i64 = 24;
```

How long a receipt answers replays after it commits.
