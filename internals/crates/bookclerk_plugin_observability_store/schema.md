# bookclerk_plugin_observability_store::schema

The three tables the store keeps and the Arrow schema of each.

Every table has one time column the store files and filters by (a log's
time, a span's start, a data point's time), stored as nanoseconds since
the Unix epoch in UTC. Resource and scope fields are flattened into
columns; the remaining attributes are one JSON object per row.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Table`](#table) | enum | One of the tables a store keeps, named as queries name it. |
| [`DATA_POINT_COLUMNS`](#data_point_columns) | constant | The `blob<N>` and `double<N>` columns `data_points` carries: as many as one point may hold. |

## Enums

### Table

```rust
pub enum Table {
    Logs,
    Spans,
    Metrics,
    DataPoints,
}
```

One of the tables a store keeps, named as queries name it.

**Variants**

- `Logs`: Log records: `logs`.
- `Spans`: Spans: `spans`.
- `Metrics`: Metric data points: `metrics`.
- `DataPoints`: Plugins' custom data points as written: `data_points`. Each
  dataset is also queried by its own name, as a view of its rows.

#### Table::ALL

```rust
pub const ALL: [Self; 4] = _
```

Every table, in the order the store pages them out.

#### Table::name

```rust
pub fn name(self) -> &'static str
```

The table's name in SQL and its folder in the bucket.

#### Table::from_name

```rust
pub fn from_name(name: &str) -> Option<Self>
```

Parses a table name as a query writes it (case ignored); `None` for
any other name.

#### Table::time_column

```rust
pub fn time_column(self) -> &'static str
```

The column the store files rows by and filters query ranges on.

#### Table::schema

```rust
pub fn schema(self) -> SchemaRef
```

The table's Arrow schema, built once.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

## Constants

### DATA_POINT_COLUMNS

```rust
pub const DATA_POINT_COLUMNS: usize = 20;
```

The `blob<N>` and `double<N>` columns `data_points` carries: as many as
one point may hold.
