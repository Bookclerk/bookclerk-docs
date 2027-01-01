# bookclerk_library

Canonical Bookclerk library database.

`LibraryStore` is SeaORM-backed: every backend is a
[`sea_orm::DatabaseConnection`](https://docs.rs/sea_orm/latest/sea_orm/database/db_connection/struct.DatabaseConnection.html). Engine connect/migrate/proxy quirks live in
the database plugin (`bookclerk-plugin-database-sqlite` (and the optional postgres guest)); hosts open the store via
the external guest RPC. This crate owns the greenfield schema
([`migrations`](../bookclerk_library_schema/migrations.md)), typed [`entities`](../bookclerk_library_schema/entities/README.md), and the store API. See
`docs/server/database.md`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AtomicTxnBackend`](#atomictxnbackend) | trait | Backend that runs `crate::LibraryStore` named security operations as a single guest atomic batch. |
| [`NamedAtomicRunner`](#namedatomicrunner) | trait | Runs one compiled named plan as a single atomic batch. |
| [`OidcRefreshToken`](#oidcrefreshtoken) | struct | A refresh token as apps hold it: `<grant id>.<secret>`, each 32 lowercase hex digits. |
| [`ClaimedPasskey`](#claimedpasskey) | struct | The account and passkey an assertion claims to be, unverified. |
| [`PlayingPosition`](#playingposition) | struct | Where an audio file plays among the files its writer wrote for one destination, from 1. |
| [`BackendMigrateOptions`](#backendmigrateoptions) | struct | Options for a backend-to-backend library copy. |
| [`BackendMigrateSummary`](#backendmigratesummary) | struct | Per-table row counts copied (or that would be copied in dry-run mode). |
| [`ConsumeCallId`](#consumecallid) | struct | One request's identity for a consume-once op, reused by every retry of that request and never shared between requests. |
| [`OidcRpState`](#oidcrpstate) | struct | A consumed sign-in through another identity provider: what was recorded when it started (one-time; the hashed `state` is the key). |
| [`InProcessSqlite`](#inprocesssqlite) | struct | Runs compiled named plans on a local SeaORM SQLite connection. |
| [`NamedAtomicBackend`](#namedatomicbackend) | struct | An `AtomicTxnBackend` that compiles every named operation and hands the plan to a `NamedAtomicRunner`. |
| [`SessionClientInfo`](#sessionclientinfo) | struct | Parsed client presentation for a session row. |
| [`claimed_passkey`](#claimed_passkey) | function | Reads the account and passkey an assertion claims. |
| [`passkey_user_handle`](#passkey_user_handle) | function | The stable WebAuthn user handle of a user: `bookcler` in ASCII, then the user id as eight big-endian bytes. |
| [`compare_numbered`](#compare_numbered) | function | Compares two names as a person reads them: a run of ASCII digits in both is compared by its value, everything else byte by byte, so `Part 2` comes before `Part 10`. Names equal that way (`01`, `1`) are compared byte by byte, so only equal names compare equal. |
| [`numbered_before`](#numbered_before) | function | True when `b` follows `a` by a number: the first place the two names differ is a run of digits in both, and `b`'s is the larger value. False when they differ first in anything else, which says nothing of the order they play in. |
| [`order_is_recorded`](#order_is_recorded) | function | True when every file of one copy has a recorded position and no two share one, so the positions alone say how it plays. |
| [`sort_in_playing_order`](#sort_in_playing_order) | function | Puts the audio files of one copy on one destination in playing order: by recorded position when every file has its own (`order_is_recorded`), else by storage key with runs of digits compared as numbers (`compare_numbered`). |
| [`signed_in_since`](#signed_in_since) | function | Whether verified ID token claims show a sign-in made for this request. |
| [`migrate_library_backend`](#migrate_library_backend) | function | Preview a copy between the supplied stores. |
| [`preview_backend_migration`](#preview_backend_migration) | function | Counts the rows a backend copy would read, without opening the destination. |
| [`db_atomic_operation_id`](#db_atomic_operation_id) | function | Caller-owned idempotency key for an atomic attempt. |
| [`db_consume_operation_id`](#db_consume_operation_id) | function | Idempotency key of a consume-once op (`takeOidcRpState`, `takeWebauthnChallenge`) for one request. |
| [`execute_db_atomic`](#execute_db_atomic) | function | Runs a compiled named atomic as one native SQL transaction. |
| [`execute_named_atomic`](#execute_named_atomic) | function | Compiles `params` and runs the plan as one native SQL transaction. |
| [`check_password`](#check_password) | function | Checks a password as `verify_password` does, off the async workers. |
| [`check_recovery_code`](#check_recovery_code) | function | Checks a recovery code as `RecoveryCode::verify` does, off the async workers. |
| [`hash_new_password`](#hash_new_password) | function | Hashes a new password as `hash_password` does, off the async workers. |
| [`classify_session_client`](#classify_session_client) | function | Classify a User-Agent (or missing UA for API/bearer clients). |
| [`apply_merged_sources`](#apply_merged_sources) | function | Apply merged bib / editions / hints onto a wishlist row from its source snapshots. |
| [`pick_better_description`](#pick_better_description) | function | Prefer HTML blurbs over plain text; otherwise the longer string wins. |
| [`InProcessSqliteAtomic`](#inprocesssqliteatomic) | type alias | The `crate::AtomicTxnBackend` over a local SQLite connection. |
| [`MAX_CREDENTIAL_ID_BYTES`](#max_credential_id_bytes) | constant | Longest credential id WebAuthn allows, in bytes. |
| [`LEFT_BEHIND_TABLES`](#left_behind_tables) | constant | Tables the copy leaves behind on purpose, each with the reason. |
| [`MIGRATION_REQUIRES_EXCLUSIVITY`](#migration_requires_exclusivity) | constant | Explains why a data-copy request cannot safely start on today's adapters. |

## Re-exports

- [`bookclerk_library_schema::column_read`](../bookclerk_library_schema/column_read.md)
- [`bookclerk_library_schema::commit_signal`](../bookclerk_library_schema/commit_signal.md)
- [`bookclerk_secrets::database_credential`](../bookclerk_secrets/database_credential.md)
- [`bookclerk_library_schema::entities`](../bookclerk_library_schema/entities/README.md)
- [`bookclerk_library_schema::library_link`](../bookclerk_library_schema/library_link.md)
- [`bookclerk_library_schema::migrations`](../bookclerk_library_schema/migrations.md)
- `bookclerk_library_schema::QueueEntryRef`
- `bookclerk_library_schema::QueueEntryRefError`
- `bookclerk_library_schema::MAX_QUEUE_ENTRY_WORK_ID_BYTES`
- [`bookclerk_secrets::local_access`](../bookclerk_secrets/local_access.md)
- [`bookclerk_secrets::local_identity`](../bookclerk_secrets/local_identity.md)
- [`bookclerk_secrets::master_key`](../bookclerk_secrets/master_key.md)
- [`bookclerk_secrets::master_key_recovery`](../bookclerk_secrets/master_key_recovery.md)
- [`bookclerk_library_schema::proxy_txn`](../bookclerk_library_schema/proxy_txn.md)
- [`bookclerk_secrets::password`](../bookclerk_secrets/password.md)
- [`bookclerk_secrets::recovery_code`](../bookclerk_secrets/recovery_code.md)
- [`bookclerk_secrets::sealed_for`](../bookclerk_secrets/sealed_for.md)
- [`bookclerk_library_schema::sql_plan`](../bookclerk_library_schema/sql_plan/README.md)
- `atomic_ops::atomic_status`
- `atomic_ops::AcquireWriteGuard`
- `atomic_ops::DbAtomicParams`
- `atomic_ops::DbAtomicResult`
- `atomic_ops::LosingCopy`
- `atomic_txn::TypedAtomicExec`
- `backup::encode::CanonicalObject`
- `backup::encode::CHUNK_TARGET_UNCOMPRESSED_BYTES`
- `backup::repository::BackupRepository`
- `backup::restore::restore_backup_unit`
- `backup::schema::library_ddl_for_schema_state`
- `backup::schema::sort_tables_by_foreign_keys`
- `backup::verify::verify_recovery_point`
- `backup::admit_canonical_schema`
- `backup::admit_canonical_statements`
- `backup::apply_admitted_sql`
- `backup::archive_backup`
- `backup::backup_library`
- `backup::extract_backup_archive`
- `backup::filter_library_pack_ddl`
- `backup::library_canonical_schema`
- `backup::library_canonical_schema_for_state`
- `backup::list_backups`
- `backup::plugin_canonical_schema_from_ddl_catalog`
- `backup::prune_automatic_backups`
- `backup::resolve_backup_spec`
- `backup::restore_backup`
- `backup::restore_backup_in_repo`
- `backup::AdapterUnitHandles`
- `backup::BackupListEntry`
- `backup::BackupManifest`
- `backup::BackupOutcome`
- `backup::BackupReason`
- `backup::BackupRequest`
- `backup::BackupResolve`
- `backup::BackupUnit`
- `backup::CanonicalDatabaseSchema`
- `backup::CanonicalExportOpts`
- `backup::CanonicalRestoreKind`
- `backup::CanonicalRestoreOpts`
- `backup::CanonicalTableSchema`
- `backup::DatabaseUnitKind`
- `backup::IdentityHighWater`
- `backup::PreparedPluginUnit`
- `backup::RestorePlan`
- `backup::SchemaBackupOpts`
- `backup::SharedAdapterUnitHandles`
- `backup::SharedUnitRebind`
- `backup::UnitHandle`
- `backup::UnitHandleControl`
- `backup::UnitRebind`
- `backup::ValidatedBackup`
- `backup::BACKUPS_DIR`
- `backup::BACKUP_FORMAT_VERSION`
- `backup::BACKUP_RETENTION`
- `backup::LIBRARY_SKIP_TABLES`
- `binding_schema::apply_binding_bootstrap`
- `binding_schema::binding_bootstrap_plan`
- [`bookclerk_keystore::CREDENTIAL_NAME` as `SYSTEMD_CREDENTIAL_NAME`](../bookclerk_keystore/README.md#credential_name)
- [`bookclerk_library_schema::host_events`](../bookclerk_library_schema/host_events.md)
- [`bookclerk_plugin_abi::AdapterBackupOps`](../bookclerk_plugin_abi/backup_ops.md#adapterbackupops)
- [`bookclerk_plugin_abi::GuestSqlPolicy`](../bookclerk_plugin_abi_sql/guest_sql.md#guestsqlpolicy)
- [`bookclerk_plugin_abi::SharedAdapterBackupOps`](../bookclerk_plugin_abi/backup_ops.md#sharedadapterbackupops)
- [`bookclerk_resolve::clean_series_name`](../bookclerk_resolve/labels.md#clean_series_name)
- [`bookclerk_resolve::Abridgement`](../bookclerk_resolve/kinds.md#abridgement)
- [`bookclerk_resolve::Entitlement`](../bookclerk_resolve/kinds.md#entitlement)
- [`bookclerk_resolve::ExpressionKind`](../bookclerk_resolve/kinds.md#expressionkind)
- [`bookclerk_resolve::HoldingAccess`](../bookclerk_resolve/kinds.md#holdingaccess)
- [`bookclerk_resolve::IdentifierScheme`](../bookclerk_resolve/kinds.md#identifierscheme)
- [`bookclerk_resolve::MediaKind`](../bookclerk_resolve/kinds.md#mediakind)
- [`bookclerk_resolve::Reporter`](../bookclerk_resolve/listing.md#reporter)
- [`bookclerk_resolve::WorkFormat`](../bookclerk_resolve/kinds.md#workformat)
- [`bookclerk_resolve::WorkKind`](../bookclerk_resolve/kinds.md#workkind)
- [`bookclerk_secrets::KeyError`](../bookclerk_secrets/error.md#keyerror)
- [`bookclerk_storefront::text::decode_html_entities`](../bookclerk_storefront/text.md#decode_html_entities)
- [`bookclerk_storefront::text::decode_html_entities_cow`](../bookclerk_storefront/text.md#decode_html_entities_cow)
- [`bookclerk_storefront::text::decode_html_entities_in_place`](../bookclerk_storefront/text.md#decode_html_entities_in_place)
- [`bookclerk_storefront::text::decode_html_entities_opt`](../bookclerk_storefront/text.md#decode_html_entities_opt)
- [`bookclerk_storefront::text::decode_html_entities_opt_in_place`](../bookclerk_storefront/text.md#decode_html_entities_opt_in_place)
- [`bookclerk_storefront::text::str_maybe_html_entity`](../bookclerk_storefront/text.md#str_maybe_html_entity)
- [`bookclerk_storefront::CreditSale`](../bookclerk_storefront/money.md#creditsale)
- [`bookclerk_storefront::OfferTerms`](../bookclerk_storefront/money.md#offerterms)
- [`bookclerk_transcript::words::SpokenWords`](../bookclerk_transcript/words.md#spokenwords)
- `db_atomic::db_atomic_request_hash`
- [`email::gravatar_hash`](email.md#gravatar_hash)
- `error::EntityKind`
- `error::LibraryError`
- `error::Missing`
- `error::Result`
- [`host_events::acquire_event_type`](../bookclerk_library_schema/host_events.md#acquire_event_type)
- [`host_events::BOOK_ACQUIRED`](../bookclerk_library_schema/host_events.md#book_acquired)
- [`host_events::BOOK_ACQUIRE_FAILED`](../bookclerk_library_schema/host_events.md#book_acquire_failed)
- [`host_events::BOOK_ACQUIRE_RESET`](../bookclerk_library_schema/host_events.md#book_acquire_reset)
- [`host_events::BOOK_DOWNLOAD_STARTED`](../bookclerk_library_schema/host_events.md#book_download_started)
- [`host_events::BOOK_QUEUED`](../bookclerk_library_schema/host_events.md#book_queued)
- [`host_events::FOLLOW_ADDED`](../bookclerk_library_schema/host_events.md#follow_added)
- [`host_events::FOLLOW_REMOVED`](../bookclerk_library_schema/host_events.md#follow_removed)
- [`host_events::FOLLOW_UPDATED`](../bookclerk_library_schema/host_events.md#follow_updated)
- [`host_events::HOLDING_ACCESS_ENDED`](../bookclerk_library_schema/host_events.md#holding_access_ended)
- [`host_events::HOLDING_ACCESS_RESTORED`](../bookclerk_library_schema/host_events.md#holding_access_restored)
- [`host_events::HOLDING_ADDED`](../bookclerk_library_schema/host_events.md#holding_added)
- [`host_events::HOLDING_REMOVED`](../bookclerk_library_schema/host_events.md#holding_removed)
- [`host_events::INGEST_BATCH_FINISHED`](../bookclerk_library_schema/host_events.md#ingest_batch_finished)
- [`host_events::PROGRESS_FINISHED`](../bookclerk_library_schema/host_events.md#progress_finished)
- [`host_events::PROGRESS_STARTED`](../bookclerk_library_schema/host_events.md#progress_started)
- [`host_events::PROGRESS_SYNCED`](../bookclerk_library_schema/host_events.md#progress_synced)
- [`host_events::PROGRESS_UPDATED`](../bookclerk_library_schema/host_events.md#progress_updated)
- [`host_events::RATING_REMOVED`](../bookclerk_library_schema/host_events.md#rating_removed)
- [`host_events::RATING_SAVED`](../bookclerk_library_schema/host_events.md#rating_saved)
- [`host_events::READING_STATUS_CHANGED`](../bookclerk_library_schema/host_events.md#reading_status_changed)
- [`host_events::REVIEW_REMOVED`](../bookclerk_library_schema/host_events.md#review_removed)
- [`host_events::REVIEW_SAVED`](../bookclerk_library_schema/host_events.md#review_saved)
- [`host_events::WISHLIST_ADDED`](../bookclerk_library_schema/host_events.md#wishlist_added)
- [`host_events::WISHLIST_REMOVED`](../bookclerk_library_schema/host_events.md#wishlist_removed)
- [`host_events::WISHLIST_UPDATED`](../bookclerk_library_schema/host_events.md#wishlist_updated)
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
- [`master_key::cache_master_key`](../bookclerk_secrets/master_key.md#cache_master_key)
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
- `migrations::apply_plugin_migrations`
- [`migrations::binding_bootstrap_type_env`](../bookclerk_library_schema/migrations.md#binding_bootstrap_type_env)
- `migrations::history_from_execute_reply`
- [`migrations::host_migration_plan`](../bookclerk_library_schema/migrations.md#host_migration_plan)
- `migrations::load_plugin_migration_history`
- [`migrations::min_supported_schema_version`](../bookclerk_library_schema/migrations.md#min_supported_schema_version)
- `migrations::next_pending_plugin_migration`
- `migrations::plugin_apply_statements`
- `migrations::plugin_binding_type_env`
- `migrations::plugin_history_session_matches`
- `migrations::plugin_journal_has_entry`
- `migrations::plugin_journal_select_request`
- `migrations::prove_plugin_migration_sequence`
- `migrations::require_history_prefix`
- `migrations::sql_string_literal`
- `migrations::PluginMigrationHistory`
- `migrations::PluginMigrationSequence`
- `migrations::ProvenPluginMigration`
- `migrations::BOOKCLERK_SCHEMA_NAMESPACE`
- [`migrations::LIBRARY_LEASES_DDL`](../bookclerk_library_schema/migrations.md#library_leases_ddl)
- `migrations::MAX_PLUGIN_MIGRATION_APPLY_ATTEMPTS`
- [`migrations::SCHEMA_MIGRATIONS_DDL`](../bookclerk_library_schema/migrations.md#schema_migrations_ddl)
- [`migrations::SCHEMA_VERSION`](../bookclerk_library_schema/migrations.md#schema_version)
- `models::branch_request_dedup_key`
- `models::catalog_subscribers_for_event`
- `models::collapse_live_subscriber_nodes`
- `models::content_kind_from_classic`
- `models::content_kind_to_classic`
- `models::event_filter_matches`
- `models::event_matches_wake_grants`
- `models::event_may_wake`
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
- `models::DiscoverLayout`
- `models::DomainEventRecord`
- `models::EmbeddingRecord`
- `models::EnqueueJobSpec`
- `models::EnqueueOutcome`
- `models::EventCatalogSubscription`
- `models::EventDeliveryFence`
- `models::EventDeliveryMetrics`
- `models::EventDeliveryRecord`
- `models::EventFacts`
- `models::EventStreamPage`
- `models::EventStreamRead`
- `models::EventStreamStart`
- `models::EventSubscriber`
- `models::EventSubscriberCatalogRecord`
- `models::EventSubscriberNodeRecord`
- `models::EventWakeGrant`
- `models::GlobalQueueEntry`
- `models::HeldAs`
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
- `models::LibraryLayout`
- `models::LinkCodeCatalog`
- `models::LinkCodeText`
- `models::ListeningProgressRecord`
- `models::MatchPercent`
- `models::OidcClientRecord`
- `models::OperatorSessionRecord`
- `models::PendingWakeProgress`
- `models::PortalIdentity`
- `models::PortalSessionKind`
- `models::PortalSessionRecord`
- `models::PublishDomainEventOutcome`
- `models::PublishDomainEventSpec`
- `models::QueueWisher`
- `models::ReadingShelf`
- `models::RequestStatus`
- `models::SecurityAuditEvent`
- `models::StoreSearchLayout`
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
- `models::UserPreferencesEdit`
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
- `models::EVENT_DELIVERY_DEFAULT_RETENTION_SECS`
- `models::EVENT_DELIVERY_MAX_ATTEMPTS`
- `models::EVENT_RESOURCE_CLASS_NETWORK`
- `models::EVENT_SUBSCRIBER_HEARTBEAT_TTL_SECS`
- `models::HOST_CONSUMER_PREFIX`
- `models::JOB_PAYLOAD_VERSION`
- `models::LINK_CODE_SOURCE`
- `models::MAX_QUEUE_NAME_LEN`
- `models::MAX_QUEUE_WISHERS`
- `models::NODE_QUEUE_PREFIX`
- `models::OPERATOR_PREFS_KEY`
- `models::QUEUE_CONTENT_TYPE_BYTES`
- `models::QUEUE_CONTENT_TYPE_JSON`
- `models::QUEUE_CONTENT_TYPE_TEXT`
- [`operator_token::read_or_create_operator_token`](operator_token.md#read_or_create_operator_token)
- [`operator_token::resolve_operator_token`](operator_token.md#resolve_operator_token)
- [`operator_token::rotate_operator_token`](operator_token.md#rotate_operator_token)
- [`operator_token::ResolveOperatorToken`](operator_token.md#resolveoperatortoken)
- [`password::check_new_password`](../bookclerk_secrets/password.md#check_new_password)
- [`password::hash_password`](../bookclerk_secrets/password.md#hash_password)
- [`password::verify_password`](../bookclerk_secrets/password.md#verify_password)
- [`password::NewPasswordProblem`](../bookclerk_secrets/password.md#newpasswordproblem)
- [`password::MAX_PASSWORD_BYTES`](../bookclerk_secrets/password.md#max_password_bytes)
- [`password::MIN_PASSWORD_CHARS`](../bookclerk_secrets/password.md#min_password_chars)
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
- `schema_walk::plan_schema_walk`
- `schema_walk::plan_schema_walk_from_state`
- `schema_walk::SchemaWalk`
- [`scope::RefreshKeeping`](scope.md#refreshkeeping)
- [`scope::SourceScope`](scope.md#sourcescope)
- [`secrets::b64_string_to_bytes`](../bookclerk_secrets/secrets/README.md#b64_string_to_bytes)
- [`secrets::build_sealed_record`](../bookclerk_secrets/secrets/README.md#build_sealed_record)
- [`secrets::bytes_to_b64_string`](../bookclerk_secrets/secrets/README.md#bytes_to_b64_string)
- [`secrets::delete_secret`](secrets.md#delete_secret)
- [`secrets::delete_secrets_for_account`](secrets.md#delete_secrets_for_account)
- [`secrets::delete_secrets_for_instance`](secrets.md#delete_secrets_for_instance)
- [`secrets::get_secret`](secrets.md#get_secret)
- [`secrets::insert_secret_if_absent`](secrets.md#insert_secret_if_absent)
- [`secrets::list_secrets`](secrets.md#list_secrets)
- [`secrets::secret_account_type`](../bookclerk_secrets/secrets/secret_account_type.md)
- [`secrets::secret_kind`](../bookclerk_secrets/secrets/secret_kind.md)
- [`secrets::unseal_secret`](../bookclerk_secrets/secrets/README.md#unseal_secret)
- [`secrets::upsert_secret`](secrets.md#upsert_secret)
- [`secrets::EncryptedSecretRecord`](../bookclerk_secrets/secrets/README.md#encryptedsecretrecord)
- [`secrets::SecretStore`](secrets.md#secretstore)
- [`secrets::FORMAT_SEALED_V2`](../bookclerk_secrets/secrets/README.md#format_sealed_v2)
- [`sql_plan::authorize_typed_request`](../bookclerk_library_schema/sql_plan/README.md#authorize_typed_request)
- `sql_plan::check_guest_read_reply`
- `sql_plan::compile_claim_event_delivery`
- `sql_plan::compile_named_request`
- [`sql_plan::execute_guest_atomic_with`](../bookclerk_library_schema/sql_plan/README.md#execute_guest_atomic_with)
- `sql_plan::execute_guest_streamed_with`
- `sql_plan::expired_receipt_prune`
- [`sql_plan::interpret_typed_exec`](../bookclerk_library_schema/README.md#interpret_typed_exec)
- [`sql_plan::proxy_insert_returning_identity`](../bookclerk_library_schema/sql_plan/README.md#proxy_insert_returning_identity)
- [`sql_plan::proxy_read_kind`](../bookclerk_library_schema/sql_plan/README.md#proxy_read_kind)
- [`sql_plan::proxy_write_kind`](../bookclerk_library_schema/sql_plan/README.md#proxy_write_kind)
- [`sql_plan::unquote_sea_identifiers`](../bookclerk_library_schema/sql_plan/README.md#unquote_sea_identifiers)
- `sql_plan::validate_execute_reply`
- [`sql_plan::validate_plan`](../bookclerk_library_schema/sql_plan/README.md#validate_plan)
- `sql_plan::validate_streamed_execute_reply`
- [`sql_plan::wake_page_for_max_binds`](../bookclerk_library_schema/sql_plan/README.md#wake_page_for_max_binds)
- [`sql_plan::AtomicSession`](../bookclerk_db_exec/README.md#atomicsession)
- [`sql_plan::CompiledAtomic`](../bookclerk_library_schema/sql_plan/README.md#compiledatomic)
- `sql_plan::GuestReadRelay`
- `sql_plan::RelayedFrame`
- `sql_plan::RECEIPT_PRUNE_BATCH`
- `sql_plan::RECEIPT_REPLAY_HOURS`
- `store::event_outbox::UndispatchedEvent`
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
- `store::library_index::HeldFormat`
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
- `store::price_history::PriceStretch`
- `store::price_history::PricedListingRow`
- `store::price_history::PRICE_HISTORY_DAYS`
- `store::price_history::SAME_QUOTE_LAG`
- `store::taste_rows::TASTE_ROWS_LAYOUT`
- `store::work_detail::genre_concepts_of`
- `store::work_detail::readership_of`
- `store::work_detail::EditionDetail`
- `store::work_detail::EditionIdentifier`
- `store::work_detail::EditionListing`
- `store::work_detail::HoldingHolder`
- `store::work_detail::ListingHolding`
- `store::work_detail::Readership`
- `store::work_detail::StoreGenres`
- `store::work_detail::WorkDetail`
- `store::work_detail::WorkGenre`
- `store::work_search::plain_description`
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
- `store::account_permissions::PermissionAnswer`
- `store::account_permissions::PermissionQuestion`
- `store::account_permissions::PermissionQuestionId`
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
- `store::chapters::ChapterLanguage`
- `store::chapters::ChapterList`
- `store::chapters::ChapterListPrune`
- `store::chapters::ChapterSource`
- `store::chapters::ChapterSourceKind`
- `store::chapters::ChapterSpan`
- `store::chapters::ChaptersOutcome`
- `store::chapters::ClaimQuality`
- `store::chapters::EditionChapters`
- `store::chapters::MarkerKind`
- `store::chapters::ProviderQuality`
- `store::chapters::CHAPTER_LIST_PRUNE_BATCH`
- `store::chapters::COPY_RUNTIME_TOLERANCE_MS`
- `store::chapters::DELIVERY_SOURCE_PREFIX`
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
- `store::cover_fingerprints::CoverPrint`
- `store::cover_fingerprints::NearCover`
- `store::cover_fingerprints::NearCovers`
- `store::cover_fingerprints::MAX_COVER_CANDIDATES`
- `store::cover_fingerprints::MAX_COVER_SCAN`
- `store::default_track`
- `store::edition_lookup_backoff`
- `store::entity_pages::main_role`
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
- `store::entity_pages::SeriesPlace`
- `store::entity_pages::TastePageCursor`
- `store::entity_pages::TastePageCursorError`
- `store::entity_pages::MAX_BROWSE_CURSOR_BYTES`
- `store::entity_pages::MAX_BROWSE_CURSOR_FIELD_BYTES`
- `store::event_outbox::deliver_after_for`
- `store::event_outbox::prepare_publish_domain_event`
- `store::event_outbox::EventPruneStep`
- `store::evidence_checks::EditionExpectation`
- `store::evidence_checks::EvidenceCheck`
- `store::evidence_checks::EvidenceSource`
- `store::evidence_checks::EvidenceVerdict`
- `store::evidence_checks::MismatchReason`
- `store::evidence_checks::MAX_EVIDENCE_SOURCE_ID_BYTES`
- `store::evidence_checks::MAX_REVIEW_PAGE`
- `store::fallback_work_key`
- `store::file_fingerprints::FilePrint`
- `store::file_fingerprints::FilePrintState`
- `store::file_fingerprints::NewFilePrint`
- `store::file_fingerprints::UnprintedFile`
- `store::file_fingerprints::MAX_PRINT_SEGMENTS`
- `store::file_fingerprints::MAX_PRINT_SEGMENT_BYTES`
- `store::furthest_acquire`
- `store::genre_listings::GenreListing`
- `store::group_by_track`
- `store::inject_dispatch_page_failures`
- `store::library_model::call_number`
- `store::library_model::edition_id_for_listing`
- `store::library_model::holding_from_book`
- `store::library_model::listing_from_book`
- `store::library_model::TitleQuery`
- `store::library_model::WorkEnrichment`
- `store::library_stats::FurthestPlace`
- `store::library_stats::PatronRating`
- `store::library_stats::PlayingNow`
- `store::library_stats::ReviewedWork`
- `store::library_stats::ShelfWork`
- `store::library_stats::WorkFacetValue`
- `store::link_codes::parse_link_code_request`
- `store::link_codes::LinkCodePlugin`
- `store::link_codes::LinkCodeRequest`
- `store::link_codes::NewLinkCode`
- `store::link_codes::RedeemedLinkCode`
- `store::link_codes::LINK_CODE_SPACING_MS`
- `store::listening::ListeningIdentifiers`
- `store::listening::ListeningMatch`
- `store::listening::ListeningProgressWrite`
- `store::listening_history::HistoryPeople`
- `store::listening_history::HistoryRead`
- `store::listening_stats::current_run`
- `store::listening_stats::longest_run`
- `store::listening_stats::longest_sitting`
- `store::listening_stats::slot_of`
- `store::listening_stats::slot_start`
- `store::listening_stats::DayListening`
- `store::listening_stats::EditionListening`
- `store::listening_stats::FinishedWork`
- `store::listening_stats::GoalKind`
- `store::listening_stats::ListeningGoal`
- `store::listening_stats::ListeningSettings`
- `store::listening_stats::ListeningSettingsEdit`
- `store::listening_stats::OutsideSession`
- `store::listening_stats::Run`
- `store::listening_stats::Sitting`
- `store::listening_stats::SlotListening`
- `store::listening_stats::StatsZone`
- `store::listening_stats::LISTENED_DAY_MS`
- `store::listening_stats::MAX_GOAL_TARGET`
- `store::listening_stats::MAX_OUTSIDE_SESSION_ID_BYTES`
- `store::listening_stats::SLOT_SECS`
- `store::oidc_grants::NewOidcRefreshGrant`
- `store::oidc_grants::OidcAuthCode`
- `store::oidc_grants::OidcCodeClient`
- `store::oidc_grants::OidcRefreshGrant`
- `store::other_language_files`
- `store::overrides::ConflictCursor`
- `store::overrides::PinOutcome`
- `store::overrides::ResolutionConflict`
- `store::overrides::MAX_CONFLICT_PAGE`
- `store::pacing::AccountPaceState`
- `store::pacing::DownloadId`
- `store::pacing::DownloadStarter`
- `store::patron_activity::FoundBook`
- `store::patron_activity::PluginChange`
- `store::patron_activity::PluginChangeKind`
- `store::patron_activity::WishProduct`
- `store::patron_activity::PLUGIN_CHANGE_DAYS`
- `store::patron_links::parse_patron_link_body`
- `store::patron_links::parse_patron_link_removal`
- `store::patron_links::NewPatronLink`
- `store::patron_links::PatronLink`
- `store::patron_links::PatronLinkBody`
- `store::patron_links::PatronLinkRemoval`
- `store::patron_links::PatronLinkToken`
- `store::patron_links::PendingPatronLink`
- `store::patron_links::PATRON_LINK_TTL_MS`
- `store::patron_places::EditionPlace`
- `store::patron_places::PatronFace`
- `store::patron_places::PatronPlace`
- `store::patron_places::PatronShare`
- `store::patron_places::Telling`
- `store::patron_places::WorkPlaces`
- `store::patron_reviews::PatronReview`
- `store::personal_events::ChangeOrigin`
- `store::personal_merge::plan_title`
- `store::personal_merge::plan_title_on`
- `store::personal_merge::plan_work_titles`
- `store::personal_merge::Agreed`
- `store::personal_merge::CopyTimelineCut`
- `store::personal_merge::LocalPersonal`
- `store::personal_merge::Observed`
- `store::personal_merge::PersonalBaseline`
- `store::personal_merge::PersonalPull`
- `store::personal_merge::PulledTimes`
- `store::personal_merge::Ratings`
- `store::personal_merge::ReadingDates`
- `store::personal_merge::RefusedValues`
- `store::personal_merge::Review`
- `store::personal_merge::Scale`
- `store::personal_merge::StoreTerms`
- `store::personal_merge::TitlePlan`
- `store::personal_merge::TitleSides`
- `store::personal_request::parse_account_permission_request`
- `store::personal_request::parse_account_scan_request`
- `store::personal_request::parse_personal_sync_request`
- `store::personal_request::parse_review_request`
- `store::personal_request::parse_work_state_ratings`
- `store::personal_request::parse_work_state_reading`
- `store::personal_request::parse_work_state_review`
- `store::personal_request::CheckedRatings`
- `store::personal_request::CheckedReading`
- `store::personal_request::CheckedReview`
- `store::personal_request::CheckedReviewEdit`
- `store::personal_request::RatingsRequest`
- `store::personal_request::ReadingRequest`
- `store::personal_request::ReviewEdit`
- `store::personal_request::ReviewRequest`
- `store::personal_request::SettledReading`
- `store::playback::reaches_end`
- `store::playback::Bookmark`
- `store::playback::BookmarkPlace`
- `store::playback::EditionProgress`
- `store::playback::EditionProgressEdit`
- `store::playback::FurthestHeard`
- `store::playback::NewPlaybackSession`
- `store::playback::OfflineListening`
- `store::playback::PlaybackChange`
- `store::playback::PlaybackEdition`
- `store::playback::PlaybackMs`
- `store::playback::PlaybackSession`
- `store::playback::PlaybackSync`
- `store::playback::PlayedCopy`
- `store::playback::PlayerKind`
- `store::playback::PositionCopy`
- `store::playback::ProgressCursor`
- `store::playback::ProgressEvent`
- `store::playback::MAX_BOOKMARKS_PER_EDITION`
- `store::playback::MAX_BOOKMARK_TITLE_BYTES`
- `store::playback::MAX_PLAYBACK_MS`
- `store::playback::MAX_PLAYER_NAME_BYTES`
- `store::playback_queue::MAX_QUEUED_WORKS`
- `store::playback_request::parse_bookmark_edit_request`
- `store::playback_request::parse_new_bookmark_request`
- `store::playback_request::parse_open_session_request`
- `store::playback_request::parse_playback_queue_request`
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
- `store::playback_request::PlaybackQueueBody`
- `store::playback_request::PlaybackSyncBody`
- `store::playback_request::PlayerKindParam`
- `store::playback_request::ProgressEditBody`
- `store::playback_request::TrackPath`
- `store::playback_request::MAX_EDITION_ID_BYTES`
- `store::playback_request::MAX_LANGUAGE_TAG_BYTES`
- `store::playback_request::MAX_PLAYBACK_BODY_BYTES`
- `store::playback_request::MAX_PLAYBACK_SYNC_BYTES`
- `store::playback_request::MAX_PLAYBACK_TRACKS`
- `store::playback_request::MAX_PREFERRED_LANGUAGES`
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
- `store::plugin_fingerprints::PrintSegments`
- `store::plugin_kv::KvEntry`
- `store::plugin_kv::KvListPage`
- `store::plugin_kv::KvPutOutcome`
- `store::plugin_kv::KvWriteSpec`
- `store::plugin_kv::KV_LIST_DEFAULT_LIMIT`
- `store::plugin_library::book_summary`
- `store::plugin_library::is_public_url`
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
- `store::sign_in_throttle::SignInAccountKey`
- `store::sign_in_throttle::SignInClientKey`
- `store::sign_in_throttle::SignInCount`
- `store::sign_in_throttle::SignInCountKey`
- `store::sign_in_throttle::SignInWithdrawal`
- `store::sign_in_throttle::MAX_SIGN_IN_CLIENTS`
- `store::sign_in_throttle::SIGN_IN_CLIENT_TTL`
- `store::sign_in_throttle::SIGN_IN_QUIET_PERIOD`
- `store::sort_audio_files`
- `store::store_entities::FillTarget`
- `store::store_entities::RelationKind`
- `store::store_entities::StoreEntityKey`
- `store::store_entities::StoreEntityKindKey`
- `store::store_entities::StoreEntityProfile`
- `store::store_personal::LocalStamps`
- `store::store_personal::PersonalSyncRun`
- `store::store_personal::PersonalSyncStatus`
- `store::store_personal::PersonalSyncTarget`
- `store::store_personal::PersonalTitle`
- `store::store_personal::PulledFields`
- `store::store_personal::UserReview`
- `store::store_personal::MAX_USER_REVIEW_BYTES`
- `store::store_personal::MAX_USER_REVIEW_TITLE_BYTES`
- `store::themes::StoredTheme`
- `store::themes::THEME_RETENTION_DAYS`
- `store::transcript_words::MAX_WORD_SEGMENTS`
- `store::transcripts::FileTranscript`
- `store::transcripts::NewCopyTranscript`
- `store::transcripts::NewFileTranscript`
- `store::transcripts::MAX_TRANSCRIPT_FILES`
- `store::usage::next_usage_day`
- `store::usage::usage_day`
- `store::user_title_state::FieldEdit`
- `store::user_title_state::UserStateEdit`
- `store::wanted_titles::LinkedWish`
- `store::wanted_titles::WantedLink`
- `store::wanted_titles::WantedTitleOutcome`
- `store::wanted_titles::WishToList`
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
- `store::ActivityJob`
- `store::AudioStream`
- `store::CandidateRef`
- `store::CandidateStore`
- `store::ChangedObject`
- `store::CopyHolder`
- `store::CopyLabel`
- `store::CopyState`
- `store::DestinationFeed`
- `store::DiscoverSubject`
- `store::EditionAcquisition`
- `store::EditionAsin`
- `store::EditionCopy`
- `store::EditionEnrichment`
- `store::EditionFile`
- `store::EditionLanguage`
- `store::EditionLookup`
- `store::EditionLookupOutcome`
- `store::EnrichAttemptOutcome`
- `store::EnrichCandidate`
- `store::EnrichCandidatePage`
- `store::EntitiesJoined`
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
- `store::HeldEdition`
- `store::HeldIdentifiers`
- `store::HeldTracks`
- `store::HoldingSelection`
- `store::JobBook`
- `store::LibraryStore`
- `store::LinkedStreams`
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
- `store::SeriesBooks`
- `store::SeriesCount`
- `store::StoreCallHit`
- `store::StoreCallKind`
- `store::StoreFeed`
- `store::StoredCandidate`
- `store::StoredDiscoverTaste`
- `store::StoredFeed`
- `store::StoredQueueRank`
- `store::StreamCursor`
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
- `store::parse_biography_request`
- `store::BiographyBody`
- `store::BiographyText`
- `store::PersonProfile`
- `store::PersonStoreId`
- `store::PersonToLookUp`
- `store::WrittenBiography`
- `store::MAX_WRITTEN_BIOGRAPHY_BYTES`
- `store::PERSON_REFRESH`
- `store::parse_follow_request`
- `store::parse_series_wish_request`
- `store::FollowEntityId`
- `store::FollowRequest`
- `store::SeriesWishRequest`
- `store::MAX_FOLLOW_ID_BYTES`
- `store::MAX_TRACK_KEY_BYTES`
- `store::parse_preferences_patch`
- `store::PatchPreferencesBody`
- `store::parse_shared_goal_request`
- `store::parse_stats_query`
- `store::parse_stats_settings_request`
- `store::GoalBody`
- `store::SharedGoalBody`
- `store::StatsAsk`
- `store::StatsPeriod`
- `store::StatsSettingsBody`
- `store::MAX_SHARED_GOAL_HOURS`
- `store::parse_taste_axis_request`
- `store::parse_taste_matches_request`
- `store::parse_taste_radar_request`
- `store::parse_taste_settings_request`
- `store::AxisChoiceBody`
- `store::MatchesRequest`
- `store::RadarBook`
- `store::RadarRequest`
- `store::TasteSettingsBody`
- `store::MAX_MATCH_BOOKS`
- `store::MAX_RADAR_TITLE_BYTES`
- `store::parse_works_filters`
- `store::ByTaste`
- `store::ListeningStage`
- `store::MatchFloor`
- `store::WorkListening`
- `store::WorkRowNames`
- `store::WorksFilters`
- `store::MAX_WORKS_FILTER_VALUES`
- `store::MAX_WORKS_FILTER_VALUE_BYTES`
- `store::passage_backoff`
- `store::section_target`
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
- `store::VECTOR_KIND_SECTION`
- `store::VECTOR_KIND_TEXT`
- `store::VECTOR_KIND_TRANSCRIPT`
- `store::VECTOR_KIND_WORK`
- `store::series_tracks`
- `store::sort_entries`
- `store::CompletedRecovery`
- `store::OwedRecoveryNotice`
- `store::RecoveryCompletion`
- `store::RecoveryRefusal`
- `store::RECOVERY_NOTICE_INTERVAL`
- `store::FollowSeen`
- `store::NotifyCursor`
- `store::NotifyPage`
- `store::NotifyQueueLimits`
- `store::WishBacklog`
- `store::MAX_NOTIFY_PAGE`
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
- [`token_hash::derive_claim_password_fingerprint`](../bookclerk_secrets/token_hash.md#derive_claim_password_fingerprint)
- [`token_hash::derive_claim_session_token`](../bookclerk_secrets/token_hash.md#derive_claim_session_token)
- [`token_hash::hash_token`](../bookclerk_secrets/token_hash.md#hash_token)
- [`token_hash::parse_claim_redeem_nonce`](../bookclerk_secrets/token_hash.md#parse_claim_redeem_nonce)
- [`token_hash::CLAIM_REDEEM_NONCE_HEX_LEN`](../bookclerk_secrets/token_hash.md#claim_redeem_nonce_hex_len)
- `store::CopySupplier`
- `store::FileOrigin`
- `store::StoredCopy`

## Modules

- [`email`](email.md): Contact-email normalization and library-backed validation.
- [`notifications`](notifications.md): Notifications: the router's rules and the shapes the library stores (`docs/adr/notifications.md`, `docs/server/notifications.md`).
- [`operator_token`](operator_token.md): Durable operator API token in `encrypted_secrets`.
- [`pacing`](pacing.md): Download pacing per store account: the limits, the operator's override, and the decision whether a download may start now.
- [`quality`](quality.md): When a store's offer is a better file than the one the library holds.
- [`scope`](scope.md): Plugin-scoped library access.
- [`secrets`](secrets.md): Encrypted secrets store: the `encrypted_secrets` table half.
- [`store_txn`](store_txn.md): Named, deadline-bound store transactions (BookclerkSQL v2).
- [`test_support`](test_support/README.md): A library store that behaves like one opened on an external database plugin, for tests.
- [`unsubscribe`](unsubscribe.md): One-click unsubscribe tokens: the link a patron notification carries so its recipient can stop that notification type at that address without signing in (RFC 8058).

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
    ) -> Pin<Box<dyn Future<Output = Result<Option<OidcRpState>>> + Send + 'async_trait>>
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
    ) -> Pin<Box<dyn Future<Output = Result<Option<EventDeliveryFence>>> + Send + 'async_trait>>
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
) -> Pin<Box<dyn Future<Output = Result<Option<OidcRpState>>> + Send + 'async_trait>>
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
(`crate::AcquireWriteGuard`).

##### Returns

For `crate::AcquireWriteGuard::ReleaseUnstored`, true exactly when
the release applied (its row update and event), false when the guard
kept it from applying. For `crate::AcquireWriteGuard::Plain`, true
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
) -> Pin<Box<dyn Future<Output = Result<Option<EventDeliveryFence>>> + Send + 'async_trait>>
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

Answers the claim's fence only; the caller reads the row back by it,
so the receipt stays small whatever the delivery carries.

Implemented by: `NamedAtomicBackend<R>`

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

### OidcRefreshToken

```rust
pub struct OidcRefreshToken {
    /* private fields */
}
```

A refresh token as apps hold it: `<grant id>.<secret>`, each 32 lowercase
hex digits.

It is a credential, so it has no `Debug` and is never logged, and
`bookclerk_config::redact` scrubs anything of this shape from logs and
reports; the database keeps only [`Self::grant_hash`](#oidcrefreshtokengrant_hash) and [`Self::token_hash`](#oidcrefreshtokentoken_hash).

#### OidcRefreshToken::new_grant

```rust
pub fn new_grant() -> Self
```

Makes the first token of a new grant.

#### OidcRefreshToken::successor

```rust
pub fn successor(&self) -> Self
```

Makes the token that replaces this one: the same grant, a new secret.

#### OidcRefreshToken::parse

```rust
pub fn parse(raw: &str) -> Option<Self>
```

Reads a token an app presents.

##### Arguments

* `raw` - The `refresh_token` or `token` parameter, as sent.

##### Returns

`None` when it does not have the shape of a token this library gives
out.

#### OidcRefreshToken::expose

```rust
pub fn expose(&self) -> &str
```

The token to hand to the app.

#### OidcRefreshToken::grant_hash

```rust
pub fn grant_hash(&self) -> String
```

SHA-256 of the grant id in hex, as stored.

#### OidcRefreshToken::token_hash

```rust
pub fn token_hash(&self) -> String
```

SHA-256 of the whole token in hex, as stored.

### ClaimedPasskey

```rust
pub struct ClaimedPasskey {
    pub user_id: i64,
    pub credential_id: String,
}
```

The account and passkey an assertion claims to be, unverified.

**Fields**

- `user_id`: `users.id` read from the user handle; always positive.
- `credential_id`: The credential id as it is stored: base64url without padding.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### PlayingPosition

```rust
pub struct PlayingPosition(/* private */);
```

Where an audio file plays among the files its writer wrote for one
destination, from 1.

Only the order of positions means anything: a copy's first file need
not be 1 (each language of a copy made once per language continues the
count of the one before).

#### PlayingPosition::from_index

```rust
pub fn from_index(index: usize) -> Option<Self>
```

The position of the file at `index`, counted from 0, in a list in
playing order; `None` past what a row can hold.

#### PlayingPosition::from_stored

```rust
pub fn from_stored(stored: Option<i64>) -> Option<Self>
```

The position a row holds; `None` when it holds none, or a value no
writer stores.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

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

### OidcRpState

```rust
pub struct OidcRpState {
    pub provider_id: String,
    pub pkce_verifier: String,
    pub nonce: String,
    pub purpose: String,
    pub user_id: Option<i64>,
    pub created_at: String,
}
```

A consumed sign-in through another identity provider: what was recorded
when it started (one-time; the hashed `state` is the key).

**Fields**

- `provider_id`: IdP id that started this authorize.
- `pkce_verifier`: PKCE verifier needed for the token exchange (never logged).
- `nonce`: Nonce expected in the id_token.
- `purpose`: `login` or `elevate`.
- `user_id`: Owner user id when purpose is elevate; absent for login.
- `created_at`: When it started (RFC 3339).

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`

### InProcessSqlite

```rust
pub struct InProcessSqlite {
    /* private fields */
}
```

Runs compiled named plans on a local SeaORM SQLite connection.

Implements: `Clone`, `Debug`, `NamedAtomicRunner`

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

## Functions

### claimed_passkey

```rust
pub fn claimed_passkey(
    user_handle: Option<&[u8]>,
    credential_id: &[u8],
) -> Option<ClaimedPasskey>
```

Reads the account and passkey an assertion claims.

#### Arguments

* `user_handle` - The assertion's `response.userHandle`, when it sent one.
* `credential_id` - The assertion's raw credential id.

#### Returns

`None` when the handle is missing or not one this library gives out, or
the credential id is empty or over [`MAX_CREDENTIAL_ID_BYTES`](#max_credential_id_bytes).

### passkey_user_handle

```rust
pub fn passkey_user_handle(user_id: i64) -> Uuid
```

The stable WebAuthn user handle of a user: `bookcler` in ASCII, then the
user id as eight big-endian bytes.

Passkeys keep the handle they were registered with, so this never
changes.

#### Arguments

* `user_id` - `users.id`.

### compare_numbered

```rust
pub fn compare_numbered(a: &str, b: &str) -> Ordering
```

Compares two names as a person reads them: a run of ASCII digits in
both is compared by its value, everything else byte by byte, so
`Part 2` comes before `Part 10`. Names equal that way (`01`, `1`) are
compared byte by byte, so only equal names compare equal.

### numbered_before

```rust
pub fn numbered_before(a: &str, b: &str) -> bool
```

True when `b` follows `a` by a number: the first place the two names
differ is a run of digits in both, and `b`'s is the larger value. False
when they differ first in anything else, which says nothing of the order
they play in.

### order_is_recorded

```rust
pub fn order_is_recorded(
    positions: impl IntoIterator<Item = Option<PlayingPosition>>,
) -> bool
```

True when every file of one copy has a recorded position and no two
share one, so the positions alone say how it plays.

#### Arguments

* `positions` - Each file's recorded position.

### sort_in_playing_order

```rust
pub fn sort_in_playing_order<T>(
    files: &mut [T],
    position: impl Fn(&T) -> Option<PlayingPosition>,
    key: impl Fn(&T) -> &str,
)
```

Puts the audio files of one copy on one destination in playing order:
by recorded position when every file has its own
([`order_is_recorded`](#order_is_recorded)), else by storage key with runs of digits
compared as numbers ([`compare_numbered`](#compare_numbered)).

#### Arguments

* `files` - The copy's audio files, in any order.
* `position` - A file's recorded position.
* `key` - A file's storage key.

### signed_in_since

```rust
pub fn signed_in_since(
    claims: Option<&Value>,
    started_at: DateTime<Utc>,
    now: DateTime<Utc>,
) -> bool
```

Whether verified ID token claims show a sign-in made for this request.

A provider that sends no `auth_time` has not confirmed anything.

#### Arguments

* `claims` - The verified claims, if the provider issued an ID token.
* `started_at` - When the person was sent to the provider.
* `now` - The current time.

#### Returns

True when `auth_time` is neither before `started_at` nor in the future,
each give or take a minute of clock difference.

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
(`lastOwner`, `empty`, …) are returned as `DbAtomicResult`, not errors.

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

### check_password

```rust
pub async fn check_password(password: &str, stored: Option<&str>) -> Result<bool>
```

Checks a password as [`verify_password`](../bookclerk_secrets/password.md#verify_password) does, off the async workers.

Without a stored hash (no such account, or one without a password) the
answer is always no, after the same amount of work, so how long a refusal
takes does not tell the cases apart.

#### Arguments

* `password` - Candidate plaintext password.
* `stored` - The account's PHC hash, when it has one.

#### Returns

`true` only when `stored` is a hash of `password`.

#### Errors

Returns `LibraryError::Other` when the stored hash cannot be read, and
`LibraryError::Unavailable` when the host is too busy.

### check_recovery_code

```rust
pub async fn check_recovery_code(code: &RecoveryCode, stored: String) -> Result<bool>
```

Checks a recovery code as `RecoveryCode::verify` does, off the async
workers.

#### Arguments

* `code` - The code as typed.
* `stored` - The hash stored for the code's selector.

#### Errors

Returns `LibraryError::Other` when the stored hash cannot be read, and
`LibraryError::Unavailable` when the host is too busy.

### hash_new_password

```rust
pub async fn hash_new_password(password: &str) -> Result<String>
```

Hashes a new password as [`hash_password`](../bookclerk_secrets/password.md#hash_password) does, off the async workers.

#### Arguments

* `password` - Plaintext password; never logged or stored.

#### Returns

The PHC-formatted Argon2id hash to store.

#### Errors

Returns `LibraryError::Other` when hashing fails, and
`LibraryError::Unavailable` when the host is too busy.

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

### InProcessSqliteAtomic

```rust
pub type InProcessSqliteAtomic = NamedAtomicBackend<InProcessSqlite>;
```

The [`crate::AtomicTxnBackend`](#atomictxnbackend) over a local SQLite connection.

## Constants

### MAX_CREDENTIAL_ID_BYTES

```rust
pub const MAX_CREDENTIAL_ID_BYTES: usize = 1023;
```

Longest credential id WebAuthn allows, in bytes.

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
