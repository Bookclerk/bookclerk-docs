# bookclerk_plugin_observability_store::query

Runs one read-only SQL query over the store's tables with DataFusion.

[`referenced_tables`](#referenced_tables) reads which of `logs`, `spans` and `metrics` the
query names, so the store loads only those; [`run`](#run) registers the loaded
rows and runs the query with DDL, DML and statements refused, a memory
cap and a row limit, then writes the answer as the JSON array of arrays
the ABI's `ObservabilityRows` carries.

| Item | Kind | Summary |
| --- | --- | --- |
| [`referenced_tables`](#referenced_tables) | function | Which of the store's tables `sql` reads. |
| [`run`](#run) | function | Runs `sql` over `tables` and answers at most `max_rows` rows. |
| [`run_within`](#run_within) | function | `run` with its operators (sorts, joins, aggregates) held to at most `operator_bytes` of memory: the store passes half its `query_memory_mib` setting. |
| [`DEFAULT_OPERATOR_BYTES`](#default_operator_bytes) | constant | Memory a query's operators may hold under `run`: half the default `query_memory_mib`. |

## Functions

### referenced_tables

```rust
pub fn referenced_tables(sql: &str) -> Result<BTreeSet<Table>, PluginError>
```

Which of the store's tables `sql` reads.

#### Errors

`invalid_params` when the SQL does not parse, is more than one
statement, or names a table the store does not keep.

### run

```rust
pub async fn run(
    sql: &str,
    tables: BTreeMap<Table, Vec<RecordBatch>>,
    max_rows: usize,
) -> Result<ObservabilityRows, PluginError>
```

Runs `sql` over `tables` and answers at most `max_rows` rows.

#### Arguments

* `sql` - One read-only query.
* `tables` - The rows of every table the query reads.
* `max_rows` - Most rows to answer; more set `truncated`.

#### Returns

The answer's columns and rows, `truncated` when rows were left out.

#### Errors

`invalid_params` when the query does not plan or run (an unknown
column, a write, a type error) or answers too many columns.

### run_within

```rust
pub async fn run_within(
    sql: &str,
    tables: BTreeMap<Table, Vec<RecordBatch>>,
    max_rows: usize,
    operator_bytes: usize,
) -> Result<ObservabilityRows, PluginError>
```

[`run`](#run) with its operators (sorts, joins, aggregates) held to at most
`operator_bytes` of memory: the store passes half its
`query_memory_mib` setting.

#### Errors

As [`run`](#run); a query whose operators need more memory is refused.

## Constants

### DEFAULT_OPERATOR_BYTES

```rust
pub const DEFAULT_OPERATOR_BYTES: usize = _;
```

Memory a query's operators may hold under [`run`]: half the default
`query_memory_mib`.
