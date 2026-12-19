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

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
