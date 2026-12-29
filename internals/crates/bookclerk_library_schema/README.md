# bookclerk_library_schema

The library database's schema layer, below the store.

What belongs here: the greenfield host schema ([`migrations`](migrations.md),
`host_schema`, `schema_walk`, `schema_state`), the typed
[`entities`](entities/README.md), the canonical SQL plans and named atomic operations the
host sends to a database plugin ([`sql_plan`](sql_plan/README.md), `atomic_ops`), the
library backup format (`backup`), and the record types and statement
builders those need. Everything here works on a bare
[`sea_orm::DatabaseConnection`](https://docs.rs/sea_orm/latest/sea_orm/database/db_connection/struct.DatabaseConnection.html) or builds SQL-v1 statements; nothing
needs a `LibraryStore`.

What may depend on what: this crate depends on the ABI, the database
executor and the leaf data crates only. `bookclerk-library` (the store)
depends on it and re-exports every module and item at its old path, so
dependents keep naming `bookclerk_library::…`. Code that needs the store
stays in `bookclerk-library`. See `docs/internals/architecture.md`.

## Re-exports

- `atomic_ops::db_atomic_request_hash`
- `atomic_ops::AcquireWriteGuard`
- `atomic_ops::DbAtomicParams`
- `atomic_ops::DbAtomicResult`
- `atomic_ops::LosingCopy`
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
- `error::EntityKind`
- `error::LibraryError`
- `error::Missing`
- `error::Result`
- [`host_events::acquire_event_type`](host_events.md#acquire_event_type)
- [`host_events::BOOK_ACQUIRED`](host_events.md#book_acquired)
- [`host_events::BOOK_ACQUIRE_FAILED`](host_events.md#book_acquire_failed)
- [`host_events::BOOK_ACQUIRE_RESET`](host_events.md#book_acquire_reset)
- [`host_events::BOOK_DOWNLOAD_STARTED`](host_events.md#book_download_started)
- [`host_events::BOOK_QUEUED`](host_events.md#book_queued)
- [`host_events::FOLLOW_ADDED`](host_events.md#follow_added)
- [`host_events::FOLLOW_REMOVED`](host_events.md#follow_removed)
- [`host_events::FOLLOW_UPDATED`](host_events.md#follow_updated)
- [`host_events::HOLDING_ACCESS_ENDED`](host_events.md#holding_access_ended)
- [`host_events::HOLDING_ACCESS_RESTORED`](host_events.md#holding_access_restored)
- [`host_events::HOLDING_ADDED`](host_events.md#holding_added)
- [`host_events::HOLDING_REMOVED`](host_events.md#holding_removed)
- [`host_events::INGEST_BATCH_FINISHED`](host_events.md#ingest_batch_finished)
- [`host_events::PROGRESS_FINISHED`](host_events.md#progress_finished)
- [`host_events::PROGRESS_STARTED`](host_events.md#progress_started)
- [`host_events::PROGRESS_SYNCED`](host_events.md#progress_synced)
- [`host_events::PROGRESS_UPDATED`](host_events.md#progress_updated)
- [`host_events::RATING_REMOVED`](host_events.md#rating_removed)
- [`host_events::RATING_SAVED`](host_events.md#rating_saved)
- [`host_events::READING_STATUS_CHANGED`](host_events.md#reading_status_changed)
- [`host_events::REVIEW_REMOVED`](host_events.md#review_removed)
- [`host_events::REVIEW_SAVED`](host_events.md#review_saved)
- [`host_events::WISHLIST_ADDED`](host_events.md#wishlist_added)
- [`host_events::WISHLIST_REMOVED`](host_events.md#wishlist_removed)
- [`host_events::WISHLIST_UPDATED`](host_events.md#wishlist_updated)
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
- `migrations::apply_plugin_migrations`
- [`migrations::binding_bootstrap_type_env`](migrations.md#binding_bootstrap_type_env)
- `migrations::history_from_execute_reply`
- [`migrations::host_migration_plan`](migrations.md#host_migration_plan)
- `migrations::load_plugin_migration_history`
- [`migrations::min_supported_schema_version`](migrations.md#min_supported_schema_version)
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
- [`migrations::LIBRARY_LEASES_DDL`](migrations.md#library_leases_ddl)
- `migrations::MAX_PLUGIN_MIGRATION_APPLY_ATTEMPTS`
- [`migrations::SCHEMA_MIGRATIONS_DDL`](migrations.md#schema_migrations_ddl)
- [`migrations::SCHEMA_VERSION`](migrations.md#schema_version)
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
- `plugin_databases::PluginDatabaseRecord`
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
- `queue_entry_ref::QueueEntryRef`
- `queue_entry_ref::QueueEntryRefError`
- `queue_entry_ref::MAX_QUEUE_ENTRY_WORK_ID_BYTES`
- `recording_track::RecordingKind`
- `recording_track::RecordingTrack`
- `typed_atomic_exec::TypedAtomicExec`
- [`bookclerk_plugin_abi::GuestSqlPolicy`](../bookclerk_plugin_abi_sql/guest_sql.md#guestsqlpolicy)
- `schema_state::SchemaState`
- `schema_state::SCHEMA_STATE_FROZEN`
- `schema_state::SCHEMA_STATE_UNRELEASED`
- `schema_walk::plan_schema_walk`
- `schema_walk::plan_schema_walk_from_state`
- `schema_walk::SchemaWalk`
- [`sql_plan::authorize_typed_request`](sql_plan/README.md#authorize_typed_request)
- `sql_plan::check_guest_read_reply`
- `sql_plan::compile_claim_event_delivery`
- `sql_plan::compile_named_request`
- [`sql_plan::execute_guest_atomic_with`](sql_plan/README.md#execute_guest_atomic_with)
- `sql_plan::execute_guest_streamed_with`
- `sql_plan::expired_receipt_prune`
- [`sql_plan::proxy_insert_returning_identity`](sql_plan/README.md#proxy_insert_returning_identity)
- [`sql_plan::proxy_read_kind`](sql_plan/README.md#proxy_read_kind)
- [`sql_plan::proxy_write_kind`](sql_plan/README.md#proxy_write_kind)
- [`sql_plan::unquote_sea_identifiers`](sql_plan/README.md#unquote_sea_identifiers)
- `sql_plan::validate_execute_reply`
- [`sql_plan::validate_plan`](sql_plan/README.md#validate_plan)
- `sql_plan::validate_streamed_execute_reply`
- [`sql_plan::wake_page_for_max_binds`](sql_plan/README.md#wake_page_for_max_binds)
- [`sql_plan::AtomicSession`](../bookclerk_db_exec/README.md#atomicsession)
- [`sql_plan::CompiledAtomic`](sql_plan/README.md#compiledatomic)
- `sql_plan::GuestReadRelay`
- `sql_plan::RelayedFrame`
- `sql_plan::RECEIPT_PRUNE_BATCH`
- `sql_plan::RECEIPT_REPLAY_HOURS`

## Modules

- [`column_read`](column_read.md): Column reads that stay correct on the host's proxied store connection.
- [`commit_signal`](commit_signal.md): Post-commit signals: in-process wake-ups for the host's background workers when a write they care about commits.
- [`entities`](entities/README.md): SeaORM entities mirroring the greenfield schema in `crate::migrations`.
- [`host_events`](host_events.md): Names of the domain events only the host publishes about books, people and their reading.
- [`library_link`](library_link.md): Named-atomic parameters for writing a resolved listing.
- [`migrations`](migrations.md): Host library schema: frozen plan steps plus the unreleased development pack.
- [`proxy_txn`](proxy_txn.md): Fail-closed transaction injects re-exported from `bookclerk_db_exec`.
- [`sql_plan`](sql_plan/README.md): Host-owned generic SQL atomic plans for database adapters. Host-owned SQL atomic plans for database plugins.
- [`test_support`](test_support/README.md): The profile executor and helpers a database test needs below the store.
- [`atomic_status`](atomic_status.md): Application status strings produced by host plan interpretation.

## Functions

### interpret_typed_exec

```rust
pub fn interpret_typed_exec(
    compiled: &CompiledAtomic,
    reply: &ExecuteReply,
    expected_hash: &str,
) -> DbAtomicResult
```

Maps a typed [`ExecuteReply`](../bookclerk_plugin_abi_sql/db_execute.md#executereply) onto a host `DbAtomicResult`.
