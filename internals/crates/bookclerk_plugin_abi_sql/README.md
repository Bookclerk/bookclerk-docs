# bookclerk_plugin_abi_sql

BookclerkSQL types, grammar and guest admission of the Bookclerk plugin
ABI.

This crate holds the database half of the ABI's hand-written code: the
typed execute DTOs ([`db_execute`](db_execute.md), [`db_execute_many`](db_execute_many.md), [`db_handles`](db_handles.md),
[`db_locks`](db_locks.md), [`db_notify`](db_notify.md), [`db_value`](db_value.md)), the SQL-v1 type checker
([`sql_types`](sql_types.md)), guest admission ([`guest_sql`](guest_sql.md)), and the text rules and
desugars the host applies ([`sql_desugar`](sql_desugar.md) and the hidden `sql_text`,
`sql_proof` and `sql_overflow` modules). See
`docs/plugins/sql-contract/v1.md` for the contract they enforce.

Depend on `bookclerk-plugin-abi` instead of this crate: it re-exports
every module and item here at the same path. This crate depends only on
`bookclerk-plugin-abi-wire` (for [`PluginError`](../bookclerk_plugin_abi_wire/error.md#pluginerror) and the schema
constants); the Cap'n Proto codecs for these types stay in
`bookclerk-plugin-abi`.

## Re-exports

- [`bookclerk_plugin_abi_wire::LimitExceeded`](../bookclerk_plugin_abi_wire/error.md#limitexceeded)
- [`bookclerk_plugin_abi_wire::PluginError`](../bookclerk_plugin_abi_wire/error.md#pluginerror)
- [`bookclerk_plugin_abi_wire::PluginErrorCode`](../bookclerk_plugin_abi_wire/error.md#pluginerrorcode)
- [`bookclerk_plugin_abi_wire::Result`](../bookclerk_plugin_abi_wire/error.md#result)
- [`bookclerk_plugin_abi_wire::ACCOUNT_PERMISSION_NEEDED`](../bookclerk_plugin_abi_wire/error.md#account_permission_needed)
- [`bookclerk_plugin_abi_wire::REFRESH_KEPT_ELSEWHERE`](../bookclerk_plugin_abi_wire/error.md#refresh_kept_elsewhere)
- [`db_execute::sql_payload_bytes`](db_execute.md#sql_payload_bytes)
- [`db_execute::sql_payload_exceeds`](db_execute.md#sql_payload_exceeds)
- [`db_execute::DbBootstrap`](db_execute.md#dbbootstrap)
- [`db_execute::DbCapabilities`](db_execute.md#dbcapabilities)
- [`db_execute::DbColumn`](db_execute.md#dbcolumn)
- [`db_execute::DbIdentityHighWater`](db_execute.md#dbidentityhighwater)
- [`db_execute::DbPlanStatementKind`](db_execute.md#dbplanstatementkind)
- [`db_execute::DbResultSelection`](db_execute.md#dbresultselection)
- [`db_execute::DbRow`](db_execute.md#dbrow)
- [`db_execute::DbTiming`](db_execute.md#dbtiming)
- [`db_execute::DbUnitHandle`](db_execute.md#dbunithandle)
- [`db_execute::ExecuteReply`](db_execute.md#executereply)
- [`db_execute::ExecuteRequest`](db_execute.md#executerequest)
- [`db_execute::IsolationReq`](db_execute.md#isolationreq)
- [`db_execute::StagedUnitCommit`](db_execute.md#stagedunitcommit)
- [`db_execute::StatementResult`](db_execute.md#statementresult)
- [`db_execute::TypedDbStatement`](db_execute.md#typeddbstatement)
- [`db_execute::FIRST_PARTY_MAX_CELL_BYTES`](db_execute.md#first_party_max_cell_bytes)
- [`db_execute::FIRST_PARTY_MAX_PAYLOAD_BYTES`](db_execute.md#first_party_max_payload_bytes)
- [`db_execute::FIRST_PARTY_MAX_RESULT_BYTES`](db_execute.md#first_party_max_result_bytes)
- [`db_execute::FIRST_PARTY_MAX_RESULT_ROWS`](db_execute.md#first_party_max_result_rows)
- [`db_execute::FIRST_PARTY_MAX_STATEMENTS`](db_execute.md#first_party_max_statements)
- [`db_execute::FIRST_PARTY_MAX_STREAMED_RESULT_BYTES`](db_execute.md#first_party_max_streamed_result_bytes)
- [`db_execute::FIRST_PARTY_MAX_STREAMED_RESULT_ROWS`](db_execute.md#first_party_max_streamed_result_rows)
- [`db_execute::HOST_MAX_STREAMED_RESULT_BYTES`](db_execute.md#host_max_streamed_result_bytes)
- [`db_execute::HOST_MAX_STREAMED_RESULT_ROWS`](db_execute.md#host_max_streamed_result_rows)
- [`db_execute::HOST_MIN_BINDS`](db_execute.md#host_min_binds)
- [`db_execute::HOST_MIN_CELL_BYTES`](db_execute.md#host_min_cell_bytes)
- [`db_execute::HOST_MIN_FUNCTION_ARGS`](db_execute.md#host_min_function_args)
- [`db_execute::HOST_MIN_PATTERN_BYTES`](db_execute.md#host_min_pattern_bytes)
- [`db_execute::HOST_MIN_PAYLOAD_BYTES`](db_execute.md#host_min_payload_bytes)
- [`db_execute::HOST_MIN_REQUEST_BYTES`](db_execute.md#host_min_request_bytes)
- [`db_execute::HOST_MIN_RESULT_BYTES`](db_execute.md#host_min_result_bytes)
- [`db_execute::HOST_MIN_RESULT_ROWS`](db_execute.md#host_min_result_rows)
- [`db_execute::HOST_MIN_SCHEMA_COLUMNS`](db_execute.md#host_min_schema_columns)
- [`db_execute::HOST_MIN_STATEMENTS`](db_execute.md#host_min_statements)
- [`db_execute::HOST_MIN_STREAMED_RESULT_BYTES`](db_execute.md#host_min_streamed_result_bytes)
- [`db_execute::HOST_MIN_STREAMED_RESULT_ROWS`](db_execute.md#host_min_streamed_result_rows)
- [`db_execute::POSTGRES_MAX_BINDS`](db_execute.md#postgres_max_binds)
- [`db_execute::POSTGRES_MAX_FUNCTION_ARGS`](db_execute.md#postgres_max_function_args)
- [`db_execute::POSTGRES_MAX_SCHEMA_COLUMNS`](db_execute.md#postgres_max_schema_columns)
- [`db_execute::SQLITE_MAX_BINDS`](db_execute.md#sqlite_max_binds)
- [`db_execute::SQLITE_MAX_FUNCTION_ARGS`](db_execute.md#sqlite_max_function_args)
- [`db_execute::SQLITE_MAX_PATTERN_BYTES`](db_execute.md#sqlite_max_pattern_bytes)
- [`db_execute::SQLITE_MAX_SCHEMA_COLUMNS`](db_execute.md#sqlite_max_schema_columns)
- [`db_execute::SQL_CONTRACT_VERSION`](db_execute.md#sql_contract_version)
- [`db_execute_many::bind_type_template`](db_execute_many.md#bind_type_template)
- [`db_execute_many::merge_bind_template`](db_execute_many.md#merge_bind_template)
- [`db_execute_many::validate_execute_many_shape`](db_execute_many.md#validate_execute_many_shape)
- [`db_execute_many::FIRST_PARTY_MAX_PARAMETER_SETS`](db_execute_many.md#first_party_max_parameter_sets)
- [`db_execute_many::HOST_MIN_PARAMETER_SETS`](db_execute_many.md#host_min_parameter_sets)
- [`db_handles::granted_lifetime`](db_handles.md#granted_lifetime)
- [`db_handles::validate_handle_id`](db_handles.md#validate_handle_id)
- [`db_handles::SnapshotOptions`](db_handles.md#snapshotoptions)
- [`db_handles::TransactionOptions`](db_handles.md#transactionoptions)
- [`db_handles::DEFAULT_SNAPSHOT_MILLIS`](db_handles.md#default_snapshot_millis)
- [`db_handles::DEFAULT_TRANSACTION_MILLIS`](db_handles.md#default_transaction_millis)
- [`db_handles::FIRST_PARTY_MAX_ADAPTER_HANDLES`](db_handles.md#first_party_max_adapter_handles)
- [`db_handles::FIRST_PARTY_MAX_SESSION_HANDLES`](db_handles.md#first_party_max_session_handles)
- [`db_handles::HOST_MAX_SNAPSHOT_MILLIS`](db_handles.md#host_max_snapshot_millis)
- [`db_handles::HOST_MAX_TRANSACTION_MILLIS`](db_handles.md#host_max_transaction_millis)
- [`db_handles::HOST_MIN_SNAPSHOT_MILLIS`](db_handles.md#host_min_snapshot_millis)
- [`db_handles::HOST_MIN_TRANSACTION_MILLIS`](db_handles.md#host_min_transaction_millis)
- [`db_handles::MAX_HANDLE_ID_BYTES`](db_handles.md#max_handle_id_bytes)
- [`db_locks::TxnLockName`](db_locks.md#txnlockname)
- [`db_notify::DbCommitNotice`](db_notify.md#dbcommitnotice)
- [`db_notify::DbNotifications`](db_notify.md#dbnotifications)
- [`db_notify::DbSubscriptionId`](db_notify.md#dbsubscriptionid)
- [`db_notify::SubscriptionChannel`](db_notify.md#subscriptionchannel)
- [`db_value::db_type_from_declared`](db_value.md#db_type_from_declared)
- [`db_value::normalize_db_value_for_column`](db_value.md#normalize_db_value_for_column)
- [`db_value::DbType`](db_value.md#dbtype)
- [`db_value::DbValue`](db_value.md#dbvalue)
- [`guest_sql::authorize_guest_sql_policy`](guest_sql.md#authorize_guest_sql_policy)
- [`guest_sql::guest_statement_kind`](guest_sql.md#guest_statement_kind)
- [`guest_sql::is_reserved_binding_name`](guest_sql.md#is_reserved_binding_name)
- [`guest_sql::parse_guest_sql_refs`](guest_sql.md#parse_guest_sql_refs)
- [`guest_sql::returning_single_row_proven`](guest_sql.md#returning_single_row_proven)
- [`guest_sql::statement_is_ddl`](guest_sql.md#statement_is_ddl)
- [`guest_sql::validate_guest_execute_request`](guest_sql.md#validate_guest_execute_request)
- [`guest_sql::validate_guest_execute_request_for_policy`](guest_sql.md#validate_guest_execute_request_for_policy)
- [`guest_sql::validate_sql_v1_grammar`](guest_sql.md#validate_sql_v1_grammar)
- [`guest_sql::GuestSqlPolicy`](guest_sql.md#guestsqlpolicy)
- [`guest_sql::GuestSqlRefs`](guest_sql.md#guestsqlrefs)
- [`guest_sql::BOOKCLERK_RESERVED_PREFIX`](guest_sql.md#bookclerk_reserved_prefix)
- [`sql_desugar::desugar_canonical_sql`](sql_desugar.md#desugar_canonical_sql)
- [`sql_desugar::desugar_execute_request`](sql_desugar.md#desugar_execute_request)
- `sql_overflow::apply_integer_overflow`
- `sql_overflow::OverflowDialect`
- `sql_proof::assert_proof_matches_sql`
- `sql_proof::IntegerArithKind`
- `sql_proof::IntegerArithSite`
- `sql_proof::PhysicalAccess`
- `sql_proof::ResolvedAssignment`
- `sql_proof::ResolvedStatement`
- `sql_proof::SchemaAction`
- `sql_proof::SqlSpan`
- `sql_proof::TextCollateSite`
- `sql_proof::PHYSICAL_STAR_COLUMN`
- `sql_text::admitted_bookclerk_sql_samples`
- `sql_text::canonical_statements_checksum`
- `sql_text::glob_expanded_like_pattern_bytes`
- `sql_text::like_pattern_sources`
- `sql_text::require_function_args_within`
- `sql_text::require_like_patterns_within`
- `sql_text::require_like_patterns_within_sets`
- `sql_text::require_portable_text`
- `sql_text::require_portable_text_binds`
- `sql_text::sql_v1_function_calls`
- `sql_text::sql_v1_helper_is_chunkable`
- `sql_text::sql_v1_pack_statements`
- `sql_text::sqlite_family_like_divmod_insert_upper_bound`
- `sql_text::sqlite_family_mechanical_len_upper_bound`
- `sql_text::text_contains_nul`
- `sql_text::LikePatternSrc`
- `sql_text::SqlFnCall`
- `sql_text::LIKE_GLOB_PATTERN_WRAP_BYTES`
- `sql_text::LIKE_GLOB_REWRITE_OVERHEAD`
- `sql_text::LIKE_GLOB_WRAP_PREFIX`
- `sql_text::LIKE_GLOB_WRAP_SUFFIX`
- `sql_text::LIKE_TO_GLOB_KEYWORD_EXTRA`
- `sql_text::SQLITE_FAMILY_DIV_MOD_NULLIF_EXTRA`
- `sql_text::SQLITE_FAMILY_INSERT_OR_IGNORE_MAX_EXTRA`
- [`sql_types::apply_schema_action_to_env`](sql_types.md#apply_schema_action_to_env)
- [`sql_types::apply_schema_sql_to_env`](sql_types.md#apply_schema_sql_to_env)
- [`sql_types::catalog_companions`](sql_types.md#catalog_companions)
- [`sql_types::catalog_page_statement`](sql_types.md#catalog_page_statement)
- [`sql_types::parse_create_index_sql`](sql_types.md#parse_create_index_sql)
- [`sql_types::parse_create_table_schema`](sql_types.md#parse_create_table_schema)
- [`sql_types::parse_drop_index_name`](sql_types.md#parse_drop_index_name)
- [`sql_types::parse_drop_table_name`](sql_types.md#parse_drop_table_name)
- [`sql_types::postgres_identity_function_name`](sql_types.md#postgres_identity_function_name)
- [`sql_types::postgres_identity_object_digest`](sql_types.md#postgres_identity_object_digest)
- [`sql_types::postgres_identity_trigger_name`](sql_types.md#postgres_identity_trigger_name)
- [`sql_types::require_sql_v1_helper_arity`](sql_types.md#require_sql_v1_helper_arity)
- [`sql_types::reserved_catalog_relation_missing`](sql_types.md#reserved_catalog_relation_missing)
- [`sql_types::sql_catalog_create_table_sql`](sql_types.md#sql_catalog_create_table_sql)
- [`sql_types::sql_catalog_page_rows`](sql_types.md#sql_catalog_page_rows)
- [`sql_types::sql_ddl_create_table_sql`](sql_types.md#sql_ddl_create_table_sql)
- [`sql_types::sql_host_bookkeeping_type_env`](sql_types.md#sql_host_bookkeeping_type_env)
- [`sql_types::sql_type_env_from_canonical_ddl`](sql_types.md#sql_type_env_from_canonical_ddl)
- [`sql_types::sql_type_env_from_canonical_statements`](sql_types.md#sql_type_env_from_canonical_statements)
- [`sql_types::sql_v1_helper_arity`](sql_types.md#sql_v1_helper_arity)
- [`sql_types::sql_v1_helper_arity_ok`](sql_types.md#sql_v1_helper_arity_ok)
- [`sql_types::sql_v1_ident_in_bounds`](sql_types.md#sql_v1_ident_in_bounds)
- [`sql_types::statement_sql_hash`](sql_types.md#statement_sql_hash)
- [`sql_types::typecheck_create_index_sql`](sql_types.md#typecheck_create_index_sql)
- [`sql_types::typecheck_execute_request`](sql_types.md#typecheck_execute_request)
- [`sql_types::ColumnReference`](sql_types.md#columnreference)
- [`sql_types::CreateIndexSchema`](sql_types.md#createindexschema)
- [`sql_types::CreateTableSchema`](sql_types.md#createtableschema)
- [`sql_types::SqlType`](sql_types.md#sqltype)
- [`sql_types::SqlTypeEnv`](sql_types.md#sqltypeenv)
- [`sql_types::INSERT_SELECT_WRAP_ALIAS`](sql_types.md#insert_select_wrap_alias)
- [`sql_types::POSTGRES_IDENT_FN_PREFIX`](sql_types.md#postgres_ident_fn_prefix)
- [`sql_types::POSTGRES_IDENT_TRIGGER_PREFIX`](sql_types.md#postgres_ident_trigger_prefix)
- [`sql_types::SQL_CATALOG_TABLE`](sql_types.md#sql_catalog_table)
- [`sql_types::SQL_DDL_TABLE`](sql_types.md#sql_ddl_table)
- [`sql_types::SQL_IDENTITY_TABLE`](sql_types.md#sql_identity_table)
- [`sql_types::SQL_SCHEMA_TABLE`](sql_types.md#sql_schema_table)
- [`sql_types::SQL_V1_JSON_OBJECT_MAX_ARGS`](sql_types.md#sql_v1_json_object_max_args)
- [`sql_types::SQL_V1_MAX_IDENT_BYTES`](sql_types.md#sql_v1_max_ident_bytes)
- [`sql_types::catalog_companions_for_action`](sql_types.md#catalog_companions_for_action)
- [`sql_types::sql_schema_create_table_sql`](sql_types.md#sql_schema_create_table_sql)
- [`sql_types::typecheck_execute_request_proofs`](sql_types.md#typecheck_execute_request_proofs)

## Modules

- [`db_execute`](db_execute.md): Typed Cap'n database data-plane (`ExecuteRequest` / `ExecuteReply`) and control-plane (`DbCapabilities`) mirrors of `plugin.capnp`.
- [`db_execute_many`](db_execute_many.md): Execute-many statements (BookclerkSQL v2, `DbStatement.parameterSets`).
- [`db_handles`](db_handles.md): Snapshot and read-write transaction handles on an adapter session (BookclerkSQL v2, `AdapterDatabaseSession.openSnapshot` / `beginTransaction` / `commitTransaction` / `rollbackTransaction`).
- [`db_locks`](db_locks.md): Named transaction-scoped locks and skip-locked claims (`AdapterExecuteRequest.locks` and `skipLockedStatements`).
- [`db_notify`](db_notify.md): Post-commit wake-up hints between processes that share a database (`AdapterDatabaseSession.subscribe` / `awaitNotifications`, and `AdapterExecuteRequest.commitNotices`).
- [`db_value`](db_value.md): Universal Cap'n database value domain (`DbValue`).
- [`guest_sql`](guest_sql.md): Host-side grammar and scope checks for guest-authored typed SQL.
- [`sql_desugar`](sql_desugar.md): Host semantic desugars for canonical Bookclerk SQL.
- [`sql_types`](sql_types.md): Bookclerk SQL v1 types, CAST matrix, and fail-closed expression checking.
