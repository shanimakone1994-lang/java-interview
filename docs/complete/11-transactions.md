# 11. Transactions

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. ACID
ACID describes a transaction's atomic, consistent, isolated, and durable behavior. Atomicity makes it all-or-nothing, consistency preserves valid state constraints, isolation limits concurrent visibility, and durability protects committed changes from later normal failures. These properties are guarantees made by the database and configuration, not by Java code alone. Applications must choose isolation and retry behavior explicitly.
**Mechanism / trade-off:** Strong isolation improves correctness but can increase locks and latency.
**Depth:** Junior: expand ACID. Middle: isolation caveats. Senior: database and failure semantics.
**Pitfalls / follow-up:** ACID consistency does not enforce all application invariants automatically.

## 2. Isolation levels
The standard levels are Read Uncommitted, Read Committed, Repeatable Read, and Serializable. Higher isolation prevents more anomalies but may reduce concurrency and increase lock or abort rates. Database implementations and MVCC behavior can differ even for the same name. The correct level depends on the data and workload's anomaly tolerance.
**Mechanism / trade-off:** Serializable may detect or block conflicts; Read Committed allows repeated reads to change.
**Depth:** Junior: name levels. Middle: compare anomalies. Senior: engine-specific behavior.
**Pitfalls / follow-up:** Do not assume all databases implement the same phantom or serialization guarantees.

## 3. Read Uncommitted
Read Uncommitted permits dirty reads, meaning a transaction can observe another transaction's uncommitted writes. It offers little isolation and is rarely appropriate for business correctness. The database may still implement stronger snapshot behavior. It may reduce locking but exposes inconsistent intermediate state.
**Mechanism / example:** Transaction A updates a balance, then Transaction B reads it before A rolls back.
**Depth:** Junior: dirty read. Middle: engine support. Senior: consistency alternatives.
**Pitfalls / follow-up:** A read is not necessarily durable or valid if its source rolls back.

## 4. Read Committed
Read Committed prevents dirty reads and generally returns only committed rows for each statement. The same transaction can see different versions of a row across statements, producing non-repeatable reads. This is a common default for OLTP systems and often balances correctness and concurrency. Application logic that needs a stable snapshot may require repeatable read or explicit locking.
**Mechanism / trade-off:** Prevent uncommitted data while allowing concurrent updates after statement snapshots.
**Depth:** Junior: dirty-read prevention. Middle: non-repeatable reads. Senior: statement versus transaction snapshot.
**Pitfalls / follow-up:** PostgreSQL Read Committed is statement-based, not equivalent to every implementation.

## 5. Repeatable Read
Repeatable Read guarantees previously read rows remain stable within the transaction in common implementations. It reduces non-repeatable reads but does not necessarily prevent every range or phantom behavior across databases. It can improve report consistency and require MVCC or locking. Write conflicts can abort or force retries.
**Mechanism / trade-off:** Stable row snapshots reduce surprise; serialization conflicts may increase aborts.
**Depth:** Junior: same row stays. Middle: phantoms. Senior: InnoDB/PostgreSQL differences.
**Pitfalls / follow-up:** Do not state every Repeatable Read level prevents all phantoms.

## 6. Serializable
Serializable provides the strongest standard isolation and aims to make concurrent execution equivalent to a serial schedule. It may use locking or serializable snapshot validation and can abort transactions on conflicts. Throughput and latency may be reduced. It is appropriate for critical invariants that cannot tolerate lost updates or phantoms.
**Mechanism / trade-off:** Lock or abort conflicts instead of allowing anomaly; retry is often required.
**Depth:** Junior: strongest level. Middle: locks/aborts. Senior: SSI and retry policy.
**Pitfalls / follow-up:** Serializable isolation does not remove application retry or external side-effect bugs.

## 7. Dirty read
A dirty read occurs when a transaction reads another transaction's uncommitted change. The value may disappear if the writer rolls back or change before commit. It violates stable snapshot assumptions and is prevented by Read Committed or stronger. It is common only at weak isolation levels or nonrelational stores.
**Mechanism / example:** Read an account while another transfer update is pending.
**Depth:** Junior: uncommitted read. Middle: isolation. Senior: MVCC semantics.
**Pitfalls / follow-up:** A dirty read may be less visible but still exist in historical or NoSQL systems.

## 8. Non-repeatable read
A non-repeatable read occurs when the same row returns different values across two reads in one transaction. Another transaction committed an update between the reads. Repeatable Read or stronger isolation prevents it by maintaining row snapshot visibility. Read Committed and Read Uncommitted may allow it.
**Mechanism / example:** Read an order status twice and see pending then shipped.
**Depth:** Junior: repeated row differs. Middle: isolation. Senior: snapshot implementation.
**Pitfalls / follow-up:** Application caching can create a similar inconsistency independently of DB isolation.

## 9. Phantom read
A phantom read occurs when a range query returns a new matching row after a previous range query in the same transaction. Another transaction inserted or deleted a row matching the predicate. Serializable or range locking/MVCC modes can prevent it. Repeatable Read behavior varies by database.
**Mechanism / example:** Count unpaid orders twice while a new unpaid order is inserted.
**Depth:** Junior: new rows. Middle: phantom prevention. Senior: predicate locking.
**Pitfalls / follow-up:** Pagination and keyset ranges can also produce logical view differences.

## 10. Lost update
A lost update happens when concurrent transactions read and modify the same value and one overwrite is discarded. Optimistic version checks or pessimistic locks prevent it. It is common in read-modify-write code with no atomic update. Database isolation level may not protect application-level arithmetic.
**Mechanism / example:** Two users add 10 to a balance from value 100 and only one add survives.
**Depth:** Junior: overwrite. Middle: locking. Senior: atomic SQL and retry.
**Pitfalls / follow-up:** A `UPDATE x=x+10` is safer than read then write for a scalar update.

## 11. PostgreSQL default
PostgreSQL defaults to Read Committed in a standard configuration. Each statement gets a snapshot and prevents dirty reads, while transactions can encounter non-repeatable reads. The isolation can be changed per transaction or session. Application conflicts and MVCC behavior should be measured.
**Mechanism / trade-off:** Read Committed balances throughput and statement consistency.
**Depth:** Junior: state default. Middle: snapshot. Senior: SSI and retries.
**Pitfalls / follow-up:** Provider or server configuration can differ, so verify the runtime setting.

## 12. MySQL default
A standard InnoDB installation commonly uses Repeatable Read. This provides stable repeated row reads but is configured and implementation-specific. MySQL options and DDL modes can change behavior. The application should verify the actual server and isolation setting.
**Mechanism / trade-off:** MVCC and next-key locks protect reads and writes differently.
**Depth:** Junior: Repeatable Read. Middle: engine differences. Senior: deadlock and gap locks.
**Pitfalls / follow-up:** Do not generalize InnoDB behavior to every MySQL-compatible engine.

## 13. Propagation
Transaction propagation defines whether a nested transactional method joins the caller's transaction or starts or suspends one. `REQUIRED`, `REQUIRES_NEW`, `SUPPORTS`, `MANDATORY`, `NOT_SUPPORTED`, `NEVER`, and `NESTED` express these policies. Propagation is a Spring transaction feature on top of database transactions. It should match the business rollback boundary.
**Mechanism / trade-off:** Join for one atomic unit, or separate for independent commit and retry.
**Depth:** Junior: join or new. Middle: propagation list. Senior: rollback and savepoints.
**Pitfalls / follow-up:** Propagation does not create a distributed transaction across databases.

## 14. Propagation.NESTED
`NESTED` uses a savepoint inside an existing transaction where the provider supports savepoints. An inner rollback can revert to that savepoint while the outer transaction continues. It is not the same as a fully independent transaction. Some JDBC/JTA providers or code paths may not support it as intended.
**Mechanism / example:** Outer payment transaction creates savepoint, inner optional work rolls back, outer can continue.
**Depth:** Junior: savepoint. Middle: provider support. Senior: JTA and rollback.
**Pitfalls / follow-up:** `NESTED` is not an independent commit or the same as `REQUIRES_NEW`.

## 15. REQUIRED vs REQUIRES_NEW
`REQUIRED` joins the current transaction or starts one if none exists, while `REQUIRES_NEW` suspends the caller transaction and starts an independent transaction. REQUIRED makes the inner work rollback with the outer transaction, while REQUIRES_NEW commits independently. The latter may leave side effects even if the outer transaction rolls back.
**Mechanism / trade-off:** Required for atomic business operation; requires-new for independent audit or retry state.
**Depth:** Junior: join versus new. Middle: rollback. Senior: distributed consistency.
**Pitfalls / follow-up:** REQUIRES_NEW should not be used merely to bypass a caller's rollback problem.

## 16. @Transactional
`@Transactional` declares begin, commit, and rollback behavior around a proxied method. It can configure propagation, isolation, timeout, read-only, and exception rollback. It is normally placed at an application service boundary. The proxy only applies to external method calls under Spring proxy settings.
**Mechanism / trade-off:** Runtime exceptions rollback by default; checked exceptions require explicit rollback configuration.
**Depth:** Junior: annotation. Middle: options. Senior: proxy and transaction manager.
**Pitfalls / follow-up:** Self-invocation, private methods, and wrong proxy mode can bypass advice.

## 17. Transaction scope
A transaction scope should cover the complete business operation and database work that must commit together. It usually belongs in a service or use-case method rather than a controller or low-level repository. Network calls and long waits should be excluded. The scope should end before DTO mapping or external side effects when possible.
**Mechanism / trade-off:** Short transaction protects data; long transaction holds locks and context state.
**Depth:** Junior: service boundary. Middle: read-only. Senior: outbox and Saga.
**Pitfalls / follow-up:** A transaction spanning Kafka or HTTP calls is not atomic across systems.

## 18. Rollback
Rollback reverses the database changes made in a transaction and releases locks and resources. Spring marks a transaction rollback according to exception policy, while JDBC/JPA exceptions may also trigger rollback. A committed external side effect cannot be undone by database rollback. The rollback boundary should therefore include only data owned by the transaction.
**Mechanism / example:** Throw an unchecked exception from a service method to mark rollback by default.
**Depth:** Junior: undo writes. Middle: exception policy. Senior: external compensation.
**Pitfalls / follow-up:** Catching a rollback exception inside the service can prevent proxy-level rollback unless rethrown or marked.

## 19. Default rollback exceptions
Spring's default transaction rule rolls back on unchecked `RuntimeException` and `Error`, not on ordinary checked exceptions. This rule exists because checked exceptions may represent recoverable business outcomes. The application can configure `rollbackFor` and `noRollbackFor`. The exact setting depends on Spring transaction manager behavior.
**Mechanism / trade-off:** Checked failure may be explicitly configured as rollback-for if it invalidates the unit of work.
**Depth:** Junior: runtime default. Middle: rollbackFor. Senior: exception taxonomy.
**Pitfalls / follow-up:** Catching and swallowing a runtime exception can prevent rollback.

## 20. Rollback for checked exceptions
To roll back on a checked exception, configure `rollbackFor=SomeCheckedException.class` or a family of exceptions. This can be passed to `@Transactional` or a transaction template. The code should distinguish recoverable responses from state invalidation. Every checked exception in the business flow should have an explicit policy.
**Mechanism / example:** `@Transactional(rollbackFor = PaymentRejectedException.class)`.
**Depth:** Junior: explicit class. Middle: exceptions. Senior: dynamic rollback rules.
**Pitfalls / follow-up:** Declaring every checked exception as rollback can defeat checked-exception recovery semantics.

## 21. Readonly transaction
A read-only transaction hints that the operation should not modify data and enables provider or database optimizations. It can also prevent accidental dirty checking or writes. It is not an enforced guarantee in every implementation and should not replace authorization or validation. The transaction should remain short and avoid network calls.
**Mechanism / trade-off:** Read-only in JPA can disable dirty checking; JDBC may configure read-only connections.
**Depth:** Junior: hint. Middle: repository. Senior: connection routing.
**Pitfalls / follow-up:** Marking a method read-only does not prevent writes if the provider or SQL bypasses safeguards.

## 22. Self-invocation
A direct method call inside the same bean bypasses the Spring proxy and therefore may skip `@Transactional`, cache, and security advice. It is a common subtle bug in Spring. Move the operation to another bean or inject a proxy-aware collaborator. AspectJ weaving can behave differently but is not the default solution to design.
**Mechanism / example:** `this.update()` bypasses proxy advice; `otherBean.update()` invokes an external proxy.
**Depth:** Junior: same-class call. Middle: separate bean. Senior: proxies and application context.
**Pitfalls / follow-up:** Testing the method directly can miss the runtime proxy behavior.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
