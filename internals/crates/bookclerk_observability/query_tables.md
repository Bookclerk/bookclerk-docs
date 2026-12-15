# bookclerk_observability::query_tables

Which of a local store's tables an observability query reads, so the
node that takes the query asks the other replicas for their unwritten
rows of just those tables.

The query is the SQL an operator sends to `POST /api/observability/query`,
so this reads untrusted text. It parses it with `sqlparser` (the parser
DataFusion uses in the store), names every relation the statements
read, and maps each the way the store does: one of its tables by name,
or, for any other bare lower-case name, a dataset of `data_points`. When
the text does not parse, it answers every table, since asking for too
many only fetches rows the store then ignores, while asking for too
few would answer with rows missing.

## Functions

### store_tables_read

```rust
pub fn store_tables_read(sql: &str) -> Vec<&'static str>
```

The store tables `sql` reads, in the order of
[`OBSERVABILITY_STORE_TABLES`](../bookclerk_plugin_abi/observability.md#observability_store_tables).

Each relation named by one bare identifier counts: a store table by its
name in any case (as the store matches them), any other dataset-shaped
name as `data_points`. A common table
expression's name counts too, which only asks for more than needed.
Qualified names (`a.b`) read nothing the store keeps, and the store
refuses them.

#### Arguments

* `sql` - The query as the operator sent it.

#### Returns

The table names; every one of them when `sql` is not one query.
