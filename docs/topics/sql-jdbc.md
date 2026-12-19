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

Set a bounded pool size, validation, connection timeout, and minimum/maximum lifetime. The pool size should align with database capacity and workload, not the number of CPUs alone.

**Follow-up:** How would you diagnose a service whose database pool has frequent wait timeouts?

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
