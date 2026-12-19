# SQL and JDBC

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. What does ACID mean?

Atomicity makes a transaction all-or-nothing. Consistency preserves valid state. Isolation separates concurrent transactions. Durability keeps committed changes after failures.

## 2. What is JDBC?

JDBC is Java's database access API. It defines connections, statements, prepared statements, result sets, metadata, and transactions.

```java
try (var connection = dataSource.getConnection();
     var statement = connection.prepareStatement("select * from users where id = ?")) {
    statement.setLong(1, 42);
    try (var result = statement.executeQuery()) { /* read */ }
}
```

## 3. Why use `PreparedStatement`?

It separates SQL structure from values, prevents SQL injection in bound parameters, supports type conversion, and can improve statement reuse.

## 4. What is a transaction isolation level?

It defines visibility and concurrency behavior under dirty reads, non-repeatable reads, phantom reads, and lost updates.

## 5. What is an index?

A data structure that accelerates lookup and ordered access at the cost of storage and write overhead. It does not automatically speed every query.

## 6. How does `EXPLAIN` help?

It exposes the database's estimated execution plan, joins, scans, and index usage. Compare plans with representative data and actual runtime where available.

## 7. What is a database deadlock?

Two transactions wait for locks held by each other. Prevent with consistent lock order, short transactions, and appropriate retries for retryable database errors.

## 8. How should connection pooling be configured?

Set a bounded pool size, connection-acquisition timeout, and minimum/maximum lifetime based on the driver, database, and workload. HikariCP is Spring Boot's common default pool, but the pool size should align with database capacity and workload—not the number of CPUs alone. A larger pool can increase database contention rather than improve throughput.

**Troubleshooting:** Compare connection-acquisition latency with SQL execution latency. Watch active, idle, and pending/waiting connections, acquisition timeouts, query duration, and database CPU/lock pressure. Check for slow queries, long transactions, leaked connections, and traffic bursts before increasing the maximum pool size. Enable leak detection only as a diagnostic aid and tune it to avoid noisy false alarms.

**Follow-up:** How would you diagnose a service whose database pool has frequent wait timeouts?

## Quick revision checklist

- Distinguish DDL, DML, query, access-control, and transaction commands; remember database dialect differences.
- Primary key identifies rows; unique constraints enforce alternate uniqueness. Null handling and identity generation vary by database.
- `DELETE`, `TRUNCATE`, and `DROP` have different scopes and vendor-specific transaction, trigger, and identity behavior.
- `WHERE` filters rows before grouping; `HAVING` filters aggregate groups. `UNION` removes duplicates; `UNION ALL` preserves them and guarantees no ordering.
- Use explicit `ORDER BY` for top-N, pagination, ranking, or “first/last” rows. Window functions retain rows; `GROUP BY` reduces them to groups.
- `EXISTS` and `IN` are logical alternatives in many cases, not guaranteed performance winners. Watch for null semantics with `NOT IN`.
- Indexes trade write/storage overhead for read improvements; verify with actual execution plans and representative data.
- Use short transactions and consistent resource ordering to reduce deadlocks. Avoid `NOLOCK` as a generic remedy because it weakens correctness.
- Normalization helps avoid update anomalies; denormalization is a measured workload trade-off. OLTP and OLAP describe different access patterns.

For query examples, SQL dialect caveats, duplicate handling, constraints, CTEs, window functions, transactions, and optimization details, see the [complete Databases / SQL / PostgreSQL guide](../complete/01-databases-sql-postgresql.md).

### Logical order of a `SELECT`

For reasoning about aliases and aggregates, the conceptual processing order is `FROM`/`JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY` → `OFFSET`/`FETCH` (or dialect-specific `LIMIT`). This explains, for example, why a select-list alias is generally unavailable in `WHERE`, and why aggregate filters belong in `HAVING`. It is a logical model, not a promise about the database's physical execution plan; the optimizer may reorder work while preserving query semantics.

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
