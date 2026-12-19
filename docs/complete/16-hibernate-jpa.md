# 16. Hibernate / JPA

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. N+1 problem
The N+1 problem occurs when a query loads N parent rows and then one additional query is issued for each parent relationship, creating 1 + N database calls. It is usually detected by SQL logging or metrics rather than by entity code alone, because lazy-loading is transparent at the point of access. Prevention depends on read shape: fetch joins for a small bounded graph, batch or subselect fetching for repeated lazy associations, entity graphs for reusable query policies, or DTO projections for read-only APIs.
**Mechanism / example:** A list of orders followed by `order.customer.name` can trigger N customer queries unless the relationship is fetched with the order query.
**Depth:** Junior: describe extra queries. Middle: compare fetch join and batching. Senior: choose projections and prevent pagination/fetch-join duplication.
**Pitfalls / follow-up:** Collecting a large graph through `JOIN FETCH` may duplicate rows and pagination incorrectly.

## 2. Lazy vs eager loading
Lazy loading delays relation retrieval until the code reads the association, while eager loading includes the relation in the initial entity query or provider loading plan. Lazy loading avoids unnecessary work for operations that do not use the relation, but it requires an active persistence context and can create unexpected SQL. Eager loading makes required data available predictably but risks loading large graphs on every query, especially for collections.
**Mechanism / trade-off:** Lazy collections suit infrequent access; eager mappings suit consistently required, small relationships.
**Depth:** Junior: define both. Middle: explain persistence-context scope. Senior: control loading per use case.
**Pitfalls / follow-up:** Global eager mappings can create N+1 or Cartesian-product behavior even when a query needs a narrow projection.

## 3. When lazy vs eager
Lazy loading is usually the safer default for collections and optional associations because each use case can decide what to fetch. Eager loading is suitable when the relation is small, invariants require it, and every caller already needs it. It should generally be avoided for large collections or as a solution to `LazyInitializationException`. The better design separates read projections from write entities where loading policy differs.
**Mechanism / example:** Load an order with billing address for checkout, but lazy-load its audit history unless an audit API requests it.
**Depth:** Junior: lazy default. Middle: map use cases. Senior: test query count and payload.
**Pitfalls / follow-up:** Eager loading annotations are coarse and can override or surprise query behavior.

## 4. LazyInitializationException
This exception means application code accessed a lazy association after the `EntityManager` or Hibernate session had closed. The fix should keep required data inside the transaction, fetch it with a join/entity graph, or load a DTO projection instead of keeping entities outside persistence scope. Opening a session in the web layer is a temporary workaround that can hide transaction and query-boundary problems. The exception is a symptom that entity state was detached from its loading context.
**Mechanism / trade-off:** Transactional service methods can return detached entities, but DTOs make the loaded data explicit.
**Depth:** Junior: persistence context closed. Middle: fetch in service. Senior: define Open Session/view policy and read boundaries.
**Pitfalls / follow-up:** Do not solve it by eager-loading every relationship or disabling the OSIV boundary without analysis.

## 5. Fetch strategies
JPA and Hibernate can use select, join, subselect, batch, and entity graph strategies to control relationship loading. Select is a separate SQL query per association; join fetches it with the owner; subselect loads a collection for a set of owners; batch groups multiple owners; and entity graphs tailor loading for a particular query. The right strategy depends on cardinality, query shape, pagination, and whether the access is read-only or transactional.
**Mechanism / example:** `@EntityGraph` can request required associations for an order search endpoint.
**Depth:** Junior: name strategies. Middle: choose join or batch. Senior: combine projection and pagination.
**Pitfalls / follow-up:** A fetch join with collections and pagination can duplicate or truncate logical rows.

## 6. @BatchSize
`@BatchSize` groups entities whose lazy collections or proxies are requested, replacing N separate queries with a bounded number of queries. For example, loading 20 orders with batch size 10 can load their lazy customers in two batches instead of 20 calls. It is easy to configure but does not solve every graph or row-count problem. Batch size should be large enough to reduce round trips but small enough to avoid large SQL and memory pressure.
**Mechanism / trade-off:** It uses an `IN`-style or provider-generated batch query rather than a join.
**Depth:** Junior: explain batching. Middle: tune size. Senior: combine with keysets and projection.
**Pitfalls / follow-up:** Batch fetching can hide N+1 instead of redesigning a query, and logs still need verification.

## 7. Entity lifecycle
An entity moves between transient, managed, detached, and removed states as the persistence context and transaction change. JPA operations determine whether Hibernate tracks identity and dirty state. A managed entity may synchronize changes on flush; a detached entity is no longer tracked; a removed entity is scheduled for deletion. Understanding lifecycle prevents accidental updates and merge misuse.
**Mechanism / example:** `persist` manages a new entity; `detach` stops tracking; `merge` copies detached state into a managed copy.
**Depth:** Junior: name states. Middle: explain transitions. Senior: model transaction boundaries.
**Pitfalls / follow-up:** Calling `persist` twice or merging the wrong instance can produce duplicate state or updates.

## 8. Entity states
Transient entities are newly constructed and not associated with a persistence context, managed entities are tracked, detached entities were managed but are no longer part of an active context, and removed entities are marked for deletion. Managed and removed state changes occur within a unit of work, while detached state can be reattached through merge or refresh. The state determines whether a call is synchronized with the database.
**Mechanism / trade-off:** Keep managed entities within service transactions and use DTOs at API boundaries.
**Depth:** Junior: identify states. Middle: explain operations. Senior: control identity and concurrency.
**Pitfalls / follow-up:** “Detached” does not mean serialization is safe or that lazy associations are fully loaded.

## 9. First-level cache
The persistence context is a first-level identity cache for entities in a unit of work. Loading the same entity by the same identity normally returns the same object and prevents duplicate managed instances. It supports dirty checking and repeatable identity, but it is not a cluster or cross-transaction cache. Its lifetime is usually the transaction or EntityManager scope.
**Mechanism / example:** Two repository calls for the same ID within one persistence context return the same managed instance.
**Depth:** Junior: persistence context cache. Middle: identity and dirty checking. Senior: flush and long-context risks.
**Pitfalls / follow-up:** A long-lived persistence context can retain a large graph and stale state.

## 10. Second-level cache
A second-level cache is shared across persistence contexts and is used to cache eligible entities or query results. It can reduce database reads but introduces invalidation, stale-read, serialization, memory, and consistency concerns. It is most useful for stable, frequently read data with clear invalidation. Every cache hit must still satisfy the application's freshness requirements.
**Mechanism / trade-off:** Entity region caching differs from query-result caching and may reduce SQL but not protect from stale joins.
**Depth:** Junior: cache across contexts. Middle: configure regions. Senior: use distributed invalidation and metrics.
**Pitfalls / follow-up:** A second-level cache is not a correctness mechanism for writes or cross-node transactions.

## 11. Configure second-level cache
Configuration includes provider selection, regions, entity `@Cacheable` or XML mapping, cache access mode, and invalidation mode. The application must define a cache provider, timeout/memory policy, and serialization support if a distributed cache is used. Query caching should be enabled only for stable query parameters and invalidated by writes. Monitoring hit ratio, misses, and invalidations prevents a cache that adds complexity without value.
**Mechanism / trade-off:** Read-only and rarely changing reference data are good candidates.
**Depth:** Junior: provider and mapping. Middle: entity/query regions. Senior: distributed consistency and eviction.
**Pitfalls / follow-up:** Caching mutable entities or many ad-hoc queries can consume memory and return stale data.

## 12. Dirty checking
Hibernate compares snapshots or generated bytecode state of managed entities with their current values during flush. If fields differ, Hibernate creates update statements for the dirty attributes. This removes some explicit `update` calls and keeps entity state synchronized with a transaction. It also means unintended mutations inside a transaction can be persisted when the transaction commits.
**Mechanism / example:** Changing `order.status` on a managed order is detected by dirty checking; no explicit `save` may be required.
**Depth:** Junior: automatic updates. Middle: flush timing. Senior: dynamic update and event auditing.
**Pitfalls / follow-up:** Mutating entities in HTTP controllers or long transactions can create hidden updates.

## 13. Flush mechanism
Flush synchronizes managed state to SQL so pending inserts, updates, and deletes execute before query or commit boundaries. JPA modes include automatic flush before queries/commit and explicit flush on request. Hibernate can flush before JPQL/HQL queries to avoid reading stale state. The exact SQL timing depends on flush mode and transaction management.
**Mechanism / trade-off:** `AUTO` is convenient, while `COMMIT` may delay SQL and hide timing differences.
**Depth:** Junior: flush sends pending SQL. Middle: explain flush-before-query. Senior: optimize batches and transaction boundaries.
**Pitfalls / follow-up:** Flush can reveal constraint violations before a later operation and is not a database commit.

## 14. persist vs merge
`persist` makes a new transient entity managed and schedules insertion when appropriate. `merge` copies the state of a detached entity into a managed instance returned by the provider. The caller must use the returned merged instance because the original detached object remains detached. `persist` is typically correct for new entities, and `merge` is mainly for detached state updates.
**Mechanism / trade-off:** Use `persist(new)` for new identity; use `merge(detached)` only when detached copy semantics are needed.
**Depth:** Junior: new versus detached. Middle: returned managed instance. Senior: avoid merge in write-only DTO updates.
**Pitfalls / follow-up:** Merging a whole entity graph can unintentionally reattach or alter associated entities.

## 15. refresh
`refresh` reloads an entity from the database and replaces in-memory state. It is useful for discarding stale changes or verifying database-generated values, but it overwrites fields that were modified after load. It must be called on a managed entity and active persistence context. The operation does not merge a detached object by itself.
**Mechanism / example:** Refresh an account after a database trigger updates a balance, provided its latest state should replace local state.
**Depth:** Junior: reload state. Middle: contrast with merge. Senior: model trigger and concurrency behavior.
**Pitfalls / follow-up:** Refreshing a large graph or aggregate can overwrite unsaved edits and invalidate optimistic state.

## 16. EntityManager vs Session
`EntityManager` is the JPA standard API, while Hibernate `Session` is the provider-specific API with additional operations and configuration behavior. Both represent a persistence context and unit of work. Applications should prefer JPA APIs for portability, using provider APIs only for features not exposed by JPA. Spring usually wraps both in repository and transaction infrastructure.
**Mechanism / trade-off:** JPA EntityManager is portable; Hibernate Session provides provider-specific control.
**Depth:** Junior: JPA interface versus implementation. Middle: know wrapping. Senior: choose API boundary carefully.
**Pitfalls / follow-up:** Mixing direct Session calls with JPA abstractions can bypass repository and transaction conventions.

## 17. Optimistic locking
Optimistic locking assumes conflicts are rare and detects them without holding database row locks for a transaction's lifetime. A version or timestamp value is compared during update, and stale writers receive an optimistic conflict exception. It improves concurrency and avoids long lock waits, while forcing callers to retry or merge changes. It is suitable for most web read-modify-write flows.
**Mechanism / trade-off:** `@Version` increments during successful updates and rejects stale versions.
**Depth:** Junior: version conflict. Middle: retry policy. Senior: lost update and detached state.
**Pitfalls / follow-up:** Optimistic locking does not protect external effects or bulk updates unless configured correctly.

## 18. Pessimistic locking
Pessimistic locking instructs the database to hold row or range locks until the transaction completes. It is useful when concurrent updates must be serialized and retries are expensive or unsafe. It adds lock wait, deadlock, and throughput risks, so it should cover only the shortest necessary critical section. The implementation also depends on isolation and database lock behavior.
**Mechanism / example:** Lock a bank balance row before calculating a withdrawal so two transactions cannot settle it concurrently.
**Depth:** Junior: row locks. Middle: use lock timeout. Senior: isolate deadlock and range-lock behavior.
**Pitfalls / follow-up:** Locking in a REST request while doing network I/O holds database resources too long.

## 19. @Version
`@Version` tells JPA to track a version column or timestamp for optimistic locking. Hibernate includes the version in update checks and increments it on a successful update. A stale detached entity fails validation instead of overwriting newer data. The version field should be managed by the provider and not mutated by application code.
**Mechanism / trade-off:** A numeric version is simple and widely supported; timestamps can be less precise.
**Depth:** Junior: annotate version field. Middle: handle exceptions. Senior: audit bulk operations and inheritance.
**Pitfalls / follow-up:** Native and bulk DML may not update or honor version state as callers expect.

## 20. Cascade operations
Cascade forwards persistence operations such as persist or remove from a parent entity to associated entities. It is convenient for aggregate ownership but can be dangerous when relationships are broad or shared. Cascade types should match the aggregate design and never become an excuse to automatically delete shared data. Each relationship should have a clear owner and lifecycle.
**Mechanism / example:** Cascade `PERSIST` for a new order and its new line items; avoid cascade remove for shared product entities.
**Depth:** Junior: cascades operations. Middle: map aggregate ownership. Senior: prevent delete and merge leakage.
**Pitfalls / follow-up:** Cascading `REMOVE` or `ALL` across a large graph can delete unexpectedly.

## 21. Cascade types
JPA cascade types include persist, merge, remove, refresh, detach, and all. Persist cascades creation, merge copies detached state, remove deletes associated entities, refresh reloads state, and detach disengages entities. They are relationship-specific, not default behavior, and should be chosen per side. The owning aggregate should control dependent lifecycle.
**Mechanism / trade-off:** A child is often cascade-persisted but not cascade-removed if it can exist independently.
**Depth:** Junior: name types. Middle: select per relationship. Senior: model aggregate invariants.
**Pitfalls / follow-up:** `CascadeType.ALL` may include remove and detach operations that are too broad.

## 22. Orphan removal
Orphan removal deletes a child entity when it is removed from an owned parent collection. It is useful for owned relationships such as order line items but inappropriate for shared or independently managed entities. The parent collection must remain the domain owner and synchronize both sides consistently. The provider executes deletion during flush after detecting the orphan.
**Mechanism / example:** Removing a line item from `order.lines` deletes that orphaned line entity.
**Depth:** Junior: delete removed children. Middle: synchronize collection. Senior: combine with versioning and batch deletion.
**Pitfalls / follow-up:** Replacing a collection or setting it null can delete owned rows unexpectedly.

## 23. OneToMany/ManyToOne
In a bidirectional one-to-many relationship, `@ManyToOne` normally owns the foreign key and `@OneToMany(mappedBy=...)` describes the inverse collection. The owner side should update relationship state consistently, while helpers maintain both sides. The database column belongs to the many side, not the collection side. Mapping and code should reflect aggregate ownership.
**Mechanism / trade-off:** `OrderLine.order_id` is owned by the `ManyToOne` side even though the order has a collection.
**Depth:** Junior: owning versus inverse. Middle: synchronize both sides. Senior: optimize loading and batch updates.
**Pitfalls / follow-up:** Setting only one side can leave in-memory state inconsistent or create extra SQL.

## 24. Bidirectional pitfalls
Bidirectional mappings require synchronized helper methods, or the in-memory collection and owning foreign key can disagree. Serialization can also recurse through both sides indefinitely. Fetch and cascade choices then amplify graph and update behavior. DTOs or explicit views are usually safer for API responses.
**Mechanism / example:** `order.addLine(line)` sets both `order.lines` and `line.order` consistently.
**Depth:** Junior: keep both sides. Middle: helper methods and DTO. Senior: audit cascade and serialization.
**Pitfalls / follow-up:** Jackson ignore annotations are often a serialization workaround, not a domain model fix.

## 25. Avoid serialization recursion
Recursion occurs when JSON or other serializers follow both sides of a bidirectional entity graph. DTO projections expose only API-relevant fields and avoid provider-managed graphs. Jackson views or managed/back references can limit traversal, but they require careful contract design. The preferred read model is independent of persistence mappings.
**Mechanism / trade-off:** Return `OrderResponse(orderId, line summaries)` instead of serializing `Order` with lazy entities.
**Depth:** Junior: use DTO. Middle: configure Jackson. Senior: define stable API projections.
**Pitfalls / follow-up:** Serialization annotations can become part of an entity graph contract that hides missing loading errors.

## 26. JPQL vs SQL
JPQL operates on entity names and component attributes, while SQL operates on tables and columns. JPQL is portable and provider-aware but still requires performance tuning and correct fetch strategy. SQL is useful for database-specific features and bulk operations but is less portable and bypasses entity lifecycle in native form. Each should be chosen for the query shape and portability requirements.
**Mechanism / trade-off:** JPQL join-fetches entity graphs; SQL or DTO projection is better for report aggregations.
**Depth:** Junior: entities versus tables. Middle: select query type. Senior: test plans and provider portability.
**Pitfalls / follow-up:** Native SQL may bypass cache, dirty checking, and entity state assumptions.

## 27. Criteria API
The Criteria API builds typed queries through Java objects rather than strings. It is useful for dynamic filters, type-safe metamodel paths, and composable predicates. It is more verbose and harder to read for static queries. Simple JPQL is often clearer unless runtime conditions generate many query combinations.
**Mechanism / example:** Add predicates for status, date range, and customer ID only when values are present.
**Depth:** Junior: dynamic query. Middle: use metamodel. Senior: prevent query explosion and injection.
**Pitfalls / follow-up:** Criteria API can hide SQL complexity and still produce inefficient plans.

## 28. JOIN FETCH
`JOIN FETCH` loads an association in the same query and can remove lazy-loading SQL for a read use case. It is suitable for bounded collections and required singular relationships, but collection joins can duplicate root rows and interact badly with pagination. The query should include only the associations needed by that operation. DTO projections may be more efficient when entities do not need to be managed.
**Mechanism / trade-off:** Fetch an order customer with `JOIN FETCH` while keeping unrelated history lazy.
**Depth:** Junior: fetch in one query. Middle: diagnose duplicate and pagination. Senior: combine with projections.
**Pitfalls / follow-up:** Multiple collection fetch joins can inflate row count and memory significantly.

## 29. Projection
A projection selects only the fields needed and may return scalar values or DTOs rather than full entities. It reduces payload and SQL work for list and report APIs. Constructor expressions and interface projections are common JPA options. A projection is not managed state, so it should not be passed into entity modification workflows without explicit design.
**Mechanism / example:** Select `new OrderSummary(id, status, total)` instead of a full `Order` graph.
**Depth:** Junior: select fields. Middle: constructor projection. Senior: align with query and API contracts.
**Pitfalls / follow-up:** Lazy associations cannot be treated as transparently available in a projection and must be included explicitly.

## 30. JPA inheritance
JPA supports single-table, joined, and table-per-concrete-class inheritance mapping. Single-table is simple and fast for polymorphic queries but may introduce nullable columns and a discriminator. Joined inheritance normalizes columns and creates joins. Table-per-class avoids joins in individual concrete queries but complicates polymorphic queries and may duplicate columns. The strategy should follow data shape and query frequency.
**Mechanism / trade-off:** Single-table favors few joins; joined favors normalized storage; table-per-class favors concrete-table isolation.
**Depth:** Junior: name strategies. Middle: compare SQL and storage. Senior: evolve schemas and polymorphic APIs.
**Pitfalls / follow-up:** Provider behavior and polymorphic deletes/queries vary by strategy and database constraints.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
