# 01. Databases / SQL / PostgreSQL

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. Why indexes
Indexes store key and row-location data to accelerate lookup, range scan, ordering, and join predicates. They trade storage and write cost for read cost and can reduce data pages visited. The optimizer considers selectivity and workload before choosing an index. An unused index is wasteful.
**Mechanism / trade-off:** Faster reads versus slower writes and disk usage.
**Depth:** Junior: lookup. Middle: selectivity. Senior: workload and maintenance.
**Pitfalls / follow-up:** Adding many indexes can degrade writes and stale statistics.

## 2. B-tree
A B-tree is a balanced ordered index structure that supports equality and range access. Internal nodes guide searches and leaf nodes hold keys and row locations. It remains balanced as rows insert and delete, making height predictable. It is the default PostgreSQL index for common comparisons.
**Mechanism / example:** `(status, created_at)` supports status filtering and date range.
**Depth:** Junior: balanced. Middle: range. Senior: bloat.
**Pitfalls / follow-up:** It is not ideal for every predicate or unsupported expression.

## 3. Composite index
A composite index orders columns left to right, so leading-column predicates are usually most useful. It can support filtering and sorting across a matching prefix. Column order should match common query predicates and equality/range patterns. Extra columns can enable covering indexes.
**Mechanism / example:** `(tenant_id,status,created_at)` supports tenant and status before range.
**Depth:** Junior: column order. Middle: prefix. Senior: plan and size.
**Pitfalls / follow-up:** An index beginning with a low-selectivity column may not help a constrained second column.

## 4. When create index
Create indexes for frequent selective predicates, join keys, sorting, uniqueness, and workload-critical paths. Confirm the benefit with representative data and `EXPLAIN`. Avoid indexes for tiny tables or write-heavy low-read columns. Monitor use and size over time.
**Mechanism / trade-off:** Read speed versus write and storage cost.
**Depth:** Junior: frequent query. Middle: plan. Senior: workload review.
**Pitfalls / follow-up:** An index must match query predicates and type compatibility.

## 5. Index disadvantages
Indexes consume disk and memory and require updates on writes. They can become stale, bloat, or be ignored by the optimizer. Each extra index adds maintenance overhead and backup size. Duplicate or unused indexes add cost without benefit.
**Mechanism / example:** Every insert updates all relevant indexes.
**Depth:** Junior: storage/write. Middle: bloat. Senior: tuning.
**Pitfalls / follow-up:** An index is not automatically used for every query containing a column.

## 6. Index cardinality
Cardinality describes the number of distinct values or distribution for a column. PostgreSQL statistics help the planner estimate selectivity and choose a scan or index strategy. Low cardinality can still be useful for a partial or filtered index. Cardinality alone does not determine the index value.
**Mechanism / trade-off:** High selectivity usually favors index lookup; broad sets may favor sequential scan.
**Depth:** Junior: distinct values. Middle: stats. Senior: skew.
**Pitfalls / follow-up:** Stale or skewed statistics can mislead the planner.

## 7. JOIN types
Common joins include INNER, LEFT, RIGHT, FULL, CROSS, and semi/anti join variants. INNER returns matching pairs, LEFT preserves unmatched left rows, RIGHT preserves right rows, and FULL preserves unmatched rows from both. Cross joins create all combinations, while semi/anti joins test existence. SQL semantics determine returned rows.
**Mechanism / example:** LEFT JOIN keeps customers with no orders.
**Depth:** Junior: types. Middle: selectivity. Senior: planning.
**Pitfalls / follow-up:** Join direction and NULL behavior affect expected rows.

## 8. INNER vs LEFT JOIN
INNER JOIN returns only rows with matches in both sides, while LEFT JOIN retains every left row and fills unmatched right fields with NULL. It is useful for optional relationships. NULL in the right side should not be confused with a missing left match. Filtering in `WHERE` versus `ON` can change LEFT JOIN semantics.
**Mechanism / trade-off:** Matches only versus preserve left.
**Depth:** Junior: difference. Middle: ON/WHERE. Senior: planner.
**Pitfalls / follow-up:** A WHERE predicate on the right table can convert a LEFT JOIN to inner-like behavior.

## 9. JOIN vs subquery
A JOIN combines result sets into columns or rows, while a subquery derives a temporary result or existence condition. The planner may transform or optimize both. Choose based on readability and the shape of returned data. Indexes and cardinality matter more than preference.
**Mechanism / example:** EXISTS is often clearer for membership; JOIN is needed for combined output.
**Depth:** Junior: two forms. Middle: planner. Senior: anti/semi.
**Pitfalls / follow-up:** Correlated subqueries can execute repeatedly and should be tested.

## 10. Correlated subquery
A correlated subquery references values from the outer query, allowing row-dependent evaluation. It can express existence or per-row calculations clearly. Performance depends on rewrites and indexes in the subquery. Uncorrelated subqueries are independent of outer rows.
**Mechanism / example:** Find employees with a salary above their department average.
**Depth:** Junior: outer reference. Middle: EXISTS. Senior: planner.
**Pitfalls / follow-up:** Poor indexes can make correlated subqueries O(n*m).

## 11. WHERE vs HAVING
WHERE filters source rows before grouping, while HAVING filters grouped results after aggregation. Aggregates cannot generally be used in WHERE because groups are not formed yet. HAVING should use aggregate expressions or grouped fields. Filter early to reduce work.
**Mechanism / example:** WHERE status='active' before count; HAVING count(*)>10 after grouping.
**Depth:** Junior: timing. Middle: optimization. Senior: plan.
**Pitfalls / follow-up:** HAVING on nonaggregate conditions is less efficient and can be replaced by WHERE.

## 12. GROUP BY
GROUP BY partitions rows by listed keys and enables aggregate operations such as count, sum, min, and max. One result row represents each key group. PostgreSQL requires selected nonaggregate columns to be grouped or functionally dependent. It can sort or hash groups depending on the plan.
**Mechanism / trade-off:** Hash grouping for memory; sort grouping for ordered output or disk spill.
**Depth:** Junior: partitions. Middle: functional dependency. Senior: memory.
**Pitfalls / follow-up:** Grouping all columns can create unexpectedly high cardinality.

## 13. When HAVING
Use HAVING for conditions over aggregate results or grouped expressions. It should not replace WHERE for filtering source rows. Use HAVING for thresholds such as count greater than 10 or sum greater than 1000. Filter conditions should stay in WHERE whenever they do not require aggregation.
**Mechanism / example:** `HAVING count(*) > 5`.
**Depth:** Junior: aggregate filter. Middle: performance. Senior: plan.
**Pitfalls / follow-up:** HAVING can hide large intermediate groups and memory pressure.

## 14. Window functions
Window functions compute values across ordered or partitioned rows without collapsing the result. They preserve every input row and add an aggregate or rank value. Frames control the subset of rows in the window. They differ from GROUP BY by not reducing row count.
**Mechanism / example:** Running balance by account ordered by transaction time.
**Depth:** Junior: preserve rows. Middle: partition/frame. Senior: plan.
**Pitfalls / follow-up:** Window sorting can be expensive and should be limited by filters.

## 15. ROW_NUMBER
ROW_NUMBER assigns a unique sequential number to rows in a window partition according to ORDER BY. It has no tie gaps. It is useful for pagination, deduplication, and top-N selection. The query should define deterministic tie-breaking.
**Mechanism / example:** `row_number() over(partition by customer_id order by created_at desc)`.
**Depth:** Junior: rank. Middle: dedupe. Senior: keyset pagination.
**Pitfalls / follow-up:** Duplicate ordering values make numbering nondeterministic.

## 16. RANK/DENSE_RANK
RANK leaves gaps after tied values, while DENSE_RANK does not. ROW_NUMBER assigns a unique position even for ties. The result depends on the window order and partition. These functions are useful for leaderboards and ranked reports.
**Mechanism / example:** Scores 100,100,90 return 1,1,3 for RANK and 1,1,2 for DENSE_RANK.
**Depth:** Junior: tie gaps. Middle: row_number. Senior: deterministic.
**Pitfalls / follow-up:** Window ordering with no tie-break can return different ranks for equal values.

## 17. PostgreSQL MVCC
PostgreSQL MVCC stores row versions and gives transactions snapshots under their isolation level. Reads generally do not block writes and dead tuples remain until vacuum. Visibility maps and transaction IDs determine which version a transaction sees. MVCC allows concurrency but adds storage and cleanup cost.
**Mechanism / trade-off:** Snapshot visibility versus dead-tuple cleanup.
**Depth:** Junior: row versions. Middle: vacuum. Senior: wraparound.
**Pitfalls / follow-up:** Long transactions retain old tuple visibility and can delay cleanup.

## 18. VACUUM
VACUUM reclaims dead tuple space for reuse and updates visibility/Free Space Map data. Full vacuum is a stronger operation that rewrites tables and has stronger locking. Autovacuum schedules routine cleanup based on table activity. Vacuum alone cannot guarantee physical file shrink.
**Mechanism / trade-off:** Routine reclaim versus full rewrite.
**Depth:** Junior: dead tuples. Middle: autovacuum. Senior: wraparound.
**Pitfalls / follow-up:** Long transactions block cleanup and can cause bloat or wraparound risk.

## 19. ANALYZE
ANALYZE collects table and column statistics that the PostgreSQL planner uses to estimate rows and selectivity. It improves plan choice for changing data distributions. Autovacuum triggers analyze based on table changes. A stale large table may need manual analyze or tuned thresholds.
**Mechanism / example:** Re-analyze after bulk data load.
**Depth:** Junior: statistics. Middle: distribution. Senior: skew.
**Pitfalls / follow-up:** Analyze without representative data cannot fix poor plan models.

## 20. EXPLAIN plan
`EXPLAIN` shows estimated execution nodes, costs, and join/index choices, while `EXPLAIN ANALYZE` executes and shows actual time and rows. It can reveal sequential scans, nested loops, hash joins, sort, and spills. Estimate differences guide index or query changes. Actual production parameters matter.
**Mechanism / trade-off:** Estimated plan versus measured runtime.
**Depth:** Junior: plan. Middle: buffers. Senior: JIT and skew.
**Pitfalls / follow-up:** `EXPLAIN ANALYZE` executes writes and may be destructive if not careful.

## 21. Optimize slow queries
Optimize slow queries by measuring actual execution, checking indexes and selectivity, reviewing joins, aggregations, and data volume, and using `EXPLAIN ANALYZE`. Update statistics and test parameter distributions. Reduce round trips and data transfer by projection and pagination. Validate changes under representative load.
**Mechanism / trade-off:** Index, query, schema, or scale improvements require workload trade-offs.
**Depth:** Junior: index. Middle: plan. Senior: system design.
**Pitfalls / follow-up:** Blind caching or adding random indexes can increase write cost without fixing the query.

## Expanded SQL reference

This reference incorporates the additional subject areas from the supplied database notes. SQL examples below use broadly familiar syntax; where syntax differs, the database is named. SQL features and transaction behavior vary by product and version, so verify exact behavior against the target database.

### SQL commands, constraints, and keys

SQL is the language used to define, query, and modify data in relational database systems. Common command groupings are DDL (`CREATE`, `ALTER`, `DROP`), DML (`INSERT`, `UPDATE`, `DELETE`), query/DQL (`SELECT`), DCL (`GRANT`, `REVOKE`), and transaction/TCL (`COMMIT`, `ROLLBACK`, `SAVEPOINT`). These are useful categories, though exact classifications can vary between learning materials and products.

- A primary key uniquely identifies each row and is non-null. A table has one primary-key constraint, which may contain multiple columns.
- A `UNIQUE` constraint enforces uniqueness and a table can have several. Whether and how many nulls it permits is database-specific; for example, PostgreSQL normally permits multiple nulls in a unique constraint, while other systems can differ.
- A foreign key enforces a relationship to a referenced unique or primary key. Nullability, `ON DELETE`, and `ON UPDATE` actions are separate design choices.
- `NOT NULL` requires a value. `DEFAULT` supplies a value when an insert omits a column or explicitly requests the default; it does not replace an explicitly supplied null unless the column also has appropriate constraints.

```sql
CREATE TABLE departments (
	department_id BIGINT PRIMARY KEY,
	name           VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE employees (
	employee_id   BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
	email         VARCHAR(320) UNIQUE,
	department_id BIGINT REFERENCES departments(department_id),
	salary        NUMERIC(12, 2) NOT NULL DEFAULT 0
);
```

Identity/auto-number syntax is vendor-specific: PostgreSQL supports identity columns; MySQL commonly uses `AUTO_INCREMENT`; SQL Server has `IDENTITY`. Do not assume generated values are gapless or predict the next ID; rollbacks and concurrent inserts can leave gaps.

### DELETE, TRUNCATE, and DROP

`DELETE` removes selected rows and supports `WHERE`; `TRUNCATE` removes all rows while retaining the table definition; `DROP` removes the table object and its data. They are not interchangeable. Logging, identity reset behavior, trigger behavior, foreign-key restrictions, locking, and rollback support vary by engine. PostgreSQL supports transactional `TRUNCATE`, whereas some other engines implicitly commit or differ in rollback behavior. Confirm the target database's semantics before relying on them. Always verify the target and row count before destructive statements, and use a transaction where the database supports the required rollback behavior.

```sql
-- Inspect the rows first, then delete only the intended subset.
SELECT employee_id FROM employees WHERE department_id = 42;
DELETE FROM employees WHERE department_id = 42;
```

### Joins, set operations, and NULL semantics

`INNER JOIN` returns matching row pairs. `LEFT JOIN` preserves all left-side rows and supplies nulls for missing right-side matches; `RIGHT JOIN` is the mirrored form, and `FULL OUTER JOIN` preserves unmatched rows from both sides where supported. A self-join uses aliases for two logical roles of the same table. A cross join produces every pair of rows, so its result cardinality is $m \times n$.

Filter conditions on the optional side of an outer join need care: putting a right-table predicate in `WHERE` can discard the null-extended rows and make the result inner-join-like. Put a predicate in `ON` when it should affect matching but preserve unmatched left rows.

`UNION` combines compatible result sets vertically and removes duplicate result rows; `UNION ALL` preserves duplicates and usually avoids the deduplication work. A union does not promise final row order unless the whole query has `ORDER BY`. A join combines related columns horizontally. `INTERSECT` returns common rows where supported. Each set-operation branch must have compatible column counts and types.

Use `IS NULL` / `IS NOT NULL` to test nulls; `= NULL` is not a valid test under SQL's three-valued logic. `COALESCE(a, b, ...)` returns the first non-null expression and is standard SQL. Functions such as `IFNULL` (MySQL) and `NVL` (Oracle) are vendor-specific alternatives. `NULLIF(a, b)` returns null when its arguments compare equal. `CASE` expresses conditional values:

```sql
SELECT employee_id,
	   CASE WHEN salary >= 100000 THEN 'senior'
			WHEN salary IS NULL THEN 'unknown'
			ELSE 'standard'
	   END AS salary_band
FROM employees;
```

### Grouping, CTEs, and subqueries

`WHERE` filters source rows before grouping; `HAVING` filters groups after aggregation. `GROUP BY` forms aggregate groups and `ORDER BY` sorts the final output. A CTE (`WITH`) names a query expression for one statement and can improve readability; it is not necessarily materialized or faster. A temporary table stores intermediate rows for a session or transaction according to database-specific lifetime rules and may be indexed. Choose based on reuse, size, optimizer behavior, and the target engine.

The **logical** processing order of a `SELECT` is approximately `FROM`/`JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY` → `OFFSET`/`FETCH` (or dialect-specific `LIMIT`). Window expressions are evaluated after filtering and grouping but before final ordering. This model explains alias and aggregate visibility; it is not the physical execution order, which the optimizer may change while preserving semantics.

A subquery may return a scalar, a row set, or a relation used by its outer query. A correlated subquery references outer-query values, but the optimizer may transform it; do not assume it physically runs once per outer row. `EXISTS` tests whether a subquery has any row; `IN` tests membership. Neither is universally faster. `NOT IN` has surprising behavior if the subquery contains null, so `NOT EXISTS` is often safer for anti-joins.

```sql
-- Employees whose salary exceeds the average in their own department.
SELECT e.employee_id, e.salary
FROM employees e
WHERE e.salary > (
	SELECT AVG(e2.salary)
	FROM employees e2
	WHERE e2.department_id = e.department_id
);

-- Find departments that currently have employees.
SELECT d.department_id, d.name
FROM departments d
WHERE EXISTS (
	SELECT 1 FROM employees e
	WHERE e.department_id = d.department_id
);
```

### Window functions and common ranking tasks

Window functions use `OVER (PARTITION BY ... ORDER BY ...)` to calculate across related rows while retaining each row. `ROW_NUMBER` assigns a unique sequence; `RANK` gives ties the same rank and leaves gaps; `DENSE_RANK` gives ties the same rank without gaps. `LAG` and `LEAD` read neighboring ordered rows, while aggregate functions can compute running or partition totals. Add a deterministic tie-breaker when row order matters.

```sql
SELECT employee_id, department_id, salary,
	   ROW_NUMBER() OVER (
		   PARTITION BY department_id
		   ORDER BY salary DESC, employee_id
	   ) AS row_num,
	   RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS salary_rank,
	   SUM(salary) OVER (
		   PARTITION BY department_id ORDER BY employee_id
		   ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
	   ) AS running_salary
FROM employees;
```

To find the second *distinct* highest salary, rank distinct salary values; `DENSE_RANK` is useful when the requirement counts distinct salary levels. `LIMIT`/`OFFSET` is supported by PostgreSQL and MySQL, while SQL Server commonly uses `TOP` or `OFFSET ... FETCH`. Large offsets can be expensive; keyset pagination is often preferable for deep pages.

```sql
WITH ranked_salaries AS (
	SELECT salary,
		   DENSE_RANK() OVER (ORDER BY salary DESC) AS salary_rank
	FROM (SELECT DISTINCT salary FROM employees WHERE salary IS NOT NULL) s
)
SELECT salary FROM ranked_salaries WHERE salary_rank = 2;
```

Other frequent interview patterns:

```sql
-- Duplicate email values (excluding nulls).
SELECT email, COUNT(*) AS occurrences
FROM employees
WHERE email IS NOT NULL
GROUP BY email
HAVING COUNT(*) > 1;

-- Highest-paid employee(s) in each department, retaining ties.
SELECT employee_id, department_id, salary
FROM (
	SELECT e.*,
		   RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS r
	FROM employees e
) ranked
WHERE r = 1;

-- Employee and manager names using a self-join.
SELECT e.employee_id, e.name, m.name AS manager_name
FROM employees e
LEFT JOIN employees m ON m.employee_id = e.manager_id;
```

“First”, “last”, “alternate”, and “Nth” rows require an explicit ordering key. A table has no inherent row order; use a stable unique tie-breaker such as a primary key. For calendar intervals, use date/time functions appropriate to the database rather than approximating months as a fixed number of days.

### Duplicate cleanup and other data-modification tasks

Before removing duplicates, define which row is authoritative and preview the rows to be removed. The following PostgreSQL-style pattern preserves the lowest `employee_id` for each non-null email; adjust the partition key and ordering to the business rule. Run inside a transaction, inspect the affected row count, and ensure the chosen unique constraint can be added afterward. Do not copy a deletion query into production without a backup and review.

```sql
WITH duplicates AS (
	SELECT employee_id,
		   ROW_NUMBER() OVER (PARTITION BY email ORDER BY employee_id) AS rn
	FROM employees
	WHERE email IS NOT NULL
)
DELETE FROM employees e
USING duplicates d
WHERE e.employee_id = d.employee_id
  AND d.rn > 1;
```

For percentages, divide a numerator by a nonzero denominator and cast to a decimal type to avoid integer division. For odd/even IDs use the database's modulo operator/function. Swapping two columns in one `UPDATE` should use expressions based on the old row values; assignment evaluation details are product-specific, so verify syntax and semantics for the chosen database.

### Views, procedures, functions, triggers, and cursors

A regular view stores a query definition rather than a separate copy of query results; materialized views store results and need refresh. Updatability, security behavior, and materialized-view support vary by database. Stored procedures and functions also have database-specific rules for return values, transaction control, side effects, and invocation syntax, so avoid universal claims such as “functions cannot modify data.” Use these objects when they improve encapsulation, permissions, or operational design, and keep application logic understandable.

Triggers run automatically for configured events, commonly row- or statement-level data changes. Their ordering, supported events, and interaction with bulk operations are engine-specific. Hidden trigger side effects can complicate debugging and bulk loads. Cursors process rows incrementally and can be useful when procedural row-by-row work is unavoidable, but set-based SQL is generally preferable for bulk transformations.

### Indexes, execution plans, and partitioning

An index can accelerate selective filters, joins, ordering, and uniqueness checks, at the cost of storage and write maintenance. Composite-index usefulness depends on its leading columns and the actual predicates; partial, expression, and covering-index features are database-specific. Create indexes from measured query patterns, not generic rules alone.

“Clustered index” is not a portable physical-storage guarantee. SQL Server and InnoDB organize table storage around a clustered key; PostgreSQL's `CLUSTER` rewrites a table according to an index but does not continuously maintain that physical order. Verify the target engine before applying textbook clustered/non-clustered comparisons. Index fragmentation and maintenance terminology also differ across databases; PostgreSQL commonly discusses dead tuples and index/table bloat rather than applying a generic `OPTIMIZE TABLE` recipe.

`EXPLAIN` displays an estimated plan; `EXPLAIN ANALYZE` executes the statement and reports actual measurements on PostgreSQL. Be careful with writes, side effects, and expensive queries when using an analyze option. Compare estimated versus actual row counts, scans, join methods, sort/hash spills, buffers, and representative parameter values. `ANALYZE` refreshes planner statistics in PostgreSQL; `VACUUM` manages dead tuples and visibility, with autovacuum handling routine maintenance. They solve different problems.

Partitioning divides one logical table into partitions, often by range, list, or hash. It can help pruning, retention, and maintenance when queries align with the partition key, but it does not automatically make every query faster and is not a substitute for indexing or sound schema design.

### Transactions, locking, and deadlocks

Transactions group operations under ACID properties. `COMMIT` makes changes durable; `ROLLBACK` undoes work still in the transaction; `SAVEPOINT` allows partial rollback where supported. Isolation levels and the exact anomalies prevented vary by engine. A deadlock occurs when transactions form a wait cycle; databases typically detect one and abort a participant. Reduce risk with consistent resource/row access order, short transactions, appropriate indexes, and retry logic for safely retryable operations.

Do not treat `NOLOCK` or read-uncommitted as a general deadlock fix: it can return dirty, duplicated, or missing data, and support/semantics differ by vendor. Lowering isolation can change correctness. Apply it only when the data contract explicitly allows the resulting anomalies.

### SQL types, dialects, and data formats

`CHAR(n)` is fixed-width according to the database's type semantics; `VARCHAR(n)` is variable-width. Padding, maximum lengths, Unicode behavior, and storage costs differ by engine. Neither type is categorically faster; choose based on meaning, constraints, and the target database. SQL is a language standard; MySQL is a database management system that implements SQL with its own extensions and behavior.

Identifier case handling and string comparison case sensitivity are separate concerns and depend on database, operating system, collation, and quoting. JSON support differs: PostgreSQL has `json` and `jsonb`, while other systems provide their own JSON types/functions. XML support is also vendor-specific. Use native structured types and indexes when supported and appropriate; do not assume every RDBMS stores or queries JSON/XML the same way.

For age or elapsed-time calculations, account for whether a birthday has occurred this year and for the database's date arithmetic rules; subtracting years alone can be off by one. In Java applications, use `java.time` for application-side date/time work and bind typed parameters through JDBC.

### OLTP and OLAP

OLTP systems serve many short, concurrent, correctness-sensitive transactions over operational data. OLAP systems support analytical scans and aggregations over large, often historical datasets. They are workload patterns, not mutually exclusive database products. Warehouses may use dimensional models and denormalization for analytical access; operational schemas commonly normalize to reduce update anomalies. Replication, ETL/ELT, and data freshness become important when analytics are separated from transactional workloads.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
