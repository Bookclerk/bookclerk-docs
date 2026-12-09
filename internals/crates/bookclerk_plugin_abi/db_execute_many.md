# bookclerk_plugin_abi::db_execute_many

Execute-many statements (BookclerkSQL v2, `DbStatement.parameterSets`).

An execute-many statement is one canonical statement with several rows of
binds. It runs once per bind set, in order, inside the batch's
transaction, and means exactly what that many consecutive statements
with the same SQL would mean: the result sums `rowsAffected` and
concatenates returned rows in set order. It takes one statement slot of
`maxStatements`, so a write of thousands of rows fits one request.

The host type-checks and authorizes the SQL once. Every set must bind the
same type at each position (a NULL fits any position), so the one proof
covers every set; each set is still held to `maxBinds`,
`maxPayloadBytes` and the other per-statement caps. An adapter may lower
a qualifying `INSERT` to fewer physical statements (it advertises
`bulkInsert`), or run the prepared statement once per set. See
`docs/plugins/sql-contract/v2.md#execute-many`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`validate_execute_many_shape`](#validate_execute_many_shape) | function | Checks the shape of an execute-many statement: no `parameters` beside the sets, a statement kind that writes, every set the same width, and the same bind type at each position across sets (NULL fits any). |
| [`bind_type_template`](#bind_type_template) | function | The binds a type checker sees for a statement: its `parameters`, or for an execute-many statement one representative per position (the first non-NULL value in that column of sets, else the first value). |
| [`merge_bind_template`](#merge_bind_template) | function | Folds one more bind row into a running type template (see `bind_type_template`) when it is compatible: the same width, and at each position the same type or a NULL on either side. |
| [`HOST_MIN_PARAMETER_SETS`](#host_min_parameter_sets) | constant | Fewest parameter sets a BookclerkSQL v2 adapter accepts in one execute-many statement. Enforced once v2 is switched on; until then an adapter may advertise `0` (no execute-many). |
| [`FIRST_PARTY_MAX_PARAMETER_SETS`](#first_party_max_parameter_sets) | constant | Parameter sets the first-party SQLite and PostgreSQL adapters accept in one execute-many statement. `maxRequestBytes` usually binds first. |

## Functions

### validate_execute_many_shape

```rust
pub fn validate_execute_many_shape(index: usize, stmt: &TypedDbStatement) -> Result<()>
```

Checks the shape of an execute-many statement: no `parameters` beside
the sets, a statement kind that writes, every set the same width, and the
same bind type at each position across sets (NULL fits any).

An ordinary statement passes unchanged.

#### Arguments

* `index` - The statement's position in its batch, for error text.
* `stmt` - The statement to check.

#### Errors

Returns [`PluginError::invalid_params`](error.md#pluginerrorinvalid_params) when the shape is wrong.

### bind_type_template

```rust
pub fn bind_type_template(index: usize, stmt: &TypedDbStatement) -> Result<Vec<DbValue>>
```

The binds a type checker sees for a statement: its `parameters`, or for
an execute-many statement one representative per position (the first
non-NULL value in that column of sets, else the first value).

#### Arguments

* `index` - The statement's position in its batch, for error text.
* `stmt` - The statement whose binds are typed.

#### Errors

Returns [`PluginError::invalid_params`](error.md#pluginerrorinvalid_params) when two sets bind different
non-NULL types at one position, or a set has the wrong width.

### merge_bind_template

```rust
pub fn merge_bind_template(template: &mut [DbValue], row: &[DbValue]) -> bool
```

Folds one more bind row into a running type template (see
[`bind_type_template`](#bind_type_template)) when it is compatible: the same width, and at
each position the same type or a NULL on either side.

#### Arguments

* `template` - One representative bind per position, updated in place
  when `row` fills a position that so far held only untyped NULLs.
* `row` - The candidate set.

#### Returns

`true` when `row` may join the same execute-many statement; the template
is unchanged when it may not.

## Constants

### HOST_MIN_PARAMETER_SETS

```rust
pub const HOST_MIN_PARAMETER_SETS: u32 = 1_000;
```

Fewest parameter sets a BookclerkSQL v2 adapter accepts in one
execute-many statement. Enforced once v2 is switched on; until then an
adapter may advertise `0` (no execute-many).

### FIRST_PARTY_MAX_PARAMETER_SETS

```rust
pub const FIRST_PARTY_MAX_PARAMETER_SETS: u32 = 10_000;
```

Parameter sets the first-party SQLite and PostgreSQL adapters accept in
one execute-many statement. `maxRequestBytes` usually binds first.
