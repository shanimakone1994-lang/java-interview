# Senior Java Engineer — Complete Interview Guide

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

This guide consolidates the topic areas from **Senior Java Engineer Complete Expanded Guide** into the repository's interview format. It is a revision map rather than a replacement for the linked detailed guides.

## 1. SDLC, Agile, and senior-engineer mindset

- SDLC stages: requirements, analysis, design, implementation, testing, deployment, and maintenance.
- Waterfall versus Agile; Scrum versus Kanban.
- Define acceptance criteria, observability, security, performance, and reliability requirements before implementation.
- Senior engineers explain trade-offs, identify failure modes, estimate blast radius, and document decisions.
- Use concrete domain examples, such as Employee or Order Management APIs, in interview answers.

## 2. OOP and SOLID

- Encapsulation, inheritance, abstraction, and polymorphism.
- Use composition and interfaces when implementation details are likely to change.
- **SOLID:** SRP, OCP, LSP, ISP, and DIP.
- Implement `equals()` consistently with `hashCode()` and follow the equals contract.
- Prefer domain value objects for immutable identity and equality semantics.

Related guides: [OOP & SOLID](oop-solid.md), [Java Basics](java-basics.md), [HashMap and equals/hashCode](../complete/10-hashmap.md).

## 3. Java versions and modern language features

### Java 8

- Lambdas and functional interfaces.
- Method references and standard functional interfaces.
- Stream pipelines, terminal operations, lazy processing, and parallel streams.
- `Optional`, `java.time`, default/static interface methods, and `CompletableFuture`.
- `map` versus `flatMap` and commonly used collectors.
- Understand `orElse` versus `orElseGet`; `orElse` eagerly evaluates its argument.

### Java 11

- `var` in local variable declarations.
- `String` methods such as `isBlank()`, `strip()`, and `lines()`.
- `Files.writeString` and `Files.readString`.
- `Collection.toArray(IntFunction)`, HTTP client, and compact modules.
- Choose APIs based on behavior and compatibility rather than novelty.

### Java 17 LTS

- Records and sealed types.
- Pattern matching for `instanceof`.
- Text blocks and switch expressions.
- Strong encapsulation and modern runtime compatibility.

### Java 21 LTS

- Virtual threads and scoped values.
- Record patterns and pattern matching for `switch`.
- Sequenced collections and sequenced sets/maps.
- Preview features and language-feature compatibility must be discussed carefully.

Related guides: [Modern Java](modern-java.md), [Java 8, 17 & 21](java-versions-8-17-21.md), [CompletableFuture](../complete/19-completablefuture.md).

## 4. String handling and immutability

- Strings are immutable and backed by their own internal representation in modern Java.
- Prefer `StringBuilder` for repeated sequential concatenation and `StringJoiner` or `joining()` for structured composition.
- Understand string interning and memory/identity comparisons.
- Use `equals()` rather than `==` for string value comparison.
- Immutable class recipe: final class, private final fields, no mutators, defensive copies, and no publication of mutable collaborators.

Related guide: [Java Basics](java-basics.md).

## 5. Collections framework and HashMap

- Collection hierarchy: `List`, `Set`, `Queue`, `Deque`, and `Map`.
- `ArrayList` versus `LinkedList`, `HashSet` versus `TreeSet`, and queue implementations.
- HashMap internals: hashing, buckets, collisions, resizing, and treeification thresholds.
- `equals()` and `hashCode()` are essential for key correctness.
- `Comparable` provides natural ordering; `Comparator` provides an external or alternate ordering.
- Avoid mutating HashMap keys after insertion.

Related guides: [Collections](collections.md), [HashMap complete guide](../complete/10-hashmap.md).

## 6. Exception handling

- Checked exceptions represent recoverable conditions; unchecked exceptions represent programming failures or state violations.
- Catch exceptions at a boundary that can meaningfully handle or translate them.
- Preserve cause chains and avoid catching broad exceptions before the real recovery point.
- Use `try-with-resources` for `AutoCloseable` resources.
- Do not expose stack traces or internal database details to API clients.
- Centralize REST exception translation with `@ControllerAdvice` and `@ExceptionHandler`.

Related guide: [Exceptions](exceptions.md).

## 7. Multithreading and concurrency

- `Runnable` returns no result; `Callable` returns a value and can throw checked exceptions.
- Use `Future` or `CompletableFuture` to coordinate asynchronous work.
- Prefer managed executors and bounded queue policies over creating threads manually.
- `synchronized`, locks, atomics, concurrent collections, and thread confinement serve different consistency needs.
- Deadlock, livelock, starvation, visibility, publication, and memory safety are interview topics.
- Use producer-consumer queues and backpressure to prevent unbounded work.
- Inventory races require atomic update or reservation semantics, not only a synchronized method.

Related guides: [Concurrency](concurrency.md), [Concurrency complete guide](../complete/09-concurrency.md), [CompletableFuture](../complete/19-completablefuture.md).

## 8. Spring Core and Spring Boot

- Inversion of Control and dependency injection.
- Constructor injection is preferred for required dependencies.
- Bean scopes: singleton, prototype, request, session, application, and custom scopes.
- `@Component`, `@Service`, `@Repository`, and `@Controller` roles.
- `@Configuration`, `@Bean`, `@Conditional`, `@Profile`, and `@ConfigurationProperties`.
- `@SpringBootApplication` combines configuration, component scanning, and auto-configuration.
- Debug startup through condition evaluation reports, logs, and the Actuator beans/health/configuration data where safely enabled.
- Externalize configuration and secrets; validate required properties at startup.
- Configure HTTP clients with connection limits, timeouts, retries, and metrics.
- Understand the MVC request lifecycle and graceful shutdown.

Related guide: [Spring & Spring Boot](spring-boot.md).

## 9. Spring MVC Employee API blueprint

- Package structure: controller, DTO, mapper, service, repository, entity, configuration, exception, and test classes.
- Separate HTTP models from persistence entities.
- Validate requests with Jakarta Bean Validation and translate errors consistently.
- Map `Entity`/`DTO` objects explicitly or with a maintained mapper.
- Put domain and transaction behavior in the service layer.
- Controllers should remain thin and handle only transport concerns.
- Repository interfaces should expose intended domain queries, not generic table operations everywhere.
- Use `@PathVariable` for resource identity, `@RequestParam` for filtering/pagination, and `@RequestBody` for structured request payloads.
- Configure a clear application port, database settings, JSON behavior, and operational endpoints.

Related guides: [REST & HTTP](rest-http.md), [Testing](testing.md), [Spring MVC complete guide](../complete/06-rest-http.md).

## 10. Spring Data JPA and Hibernate

- Entity lifecycle: transient, managed/persistent, detached, removed.
- Persistence context and identity map behavior.
- Entity relationships and ownership of `@OneToMany`, `@ManyToOne`, `@ManyToMany`, and `@OneToOne` mappings.
- Fetch strategies: `LAZY`, `EAGER`, fetch joins, entity graphs, and projections.
- Use explicit paging and batch fetching to address N+1 queries.
- Transaction propagation and isolation levels.
- Optimistic locking with versions versus pessimistic database locks.
- Indexes support queries but add write and storage cost.
- Migration tools and schema evolution should be production-managed.

Related guides: [JPA & Hibernate](jpa.md), [Hibernate complete guide](../complete/16-hibernate-jpa.md), [Transactions](../complete/11-transactions.md).

## 11. Spring Security, JWT, and OAuth2

- Security filter chain: authentication, authorization, exception translation, and session/resource-server behavior.
- JWT resource-server flow: validate issuer/audience/signature, extract claims, and map authorities.
- OAuth2 concepts: resource owner, client, authorization server, resource server, access token, refresh token, scope, and authorization grant.
- Configure protected and public routes explicitly.
- Keep authorization close to the protected resource; do not rely only on gateway checks.
- Never put secrets or sensitive data in JWT payloads.
- Support key rotation and short-lived access tokens in production.

Related guide: [REST & HTTP](rest-http.md).

## 12. Spring AOP

- Aspect, advice, join point, pointcut, and target bean.
- Advice types: before, after, after-returning, after-throwing, and around.
- Spring AOP is commonly proxy-based and therefore has self-invocation limitations.
- Use AOP for transactions, security, logging, metrics, auditing, and retry policy.
- Avoid broad pointcuts and hidden business control flow.

Related guide: [Spring & Spring Boot](spring-boot.md).

## 13. Apache Kafka internals and reliability

- Topics, partitions, replicas, brokers, offsets, consumer groups, and rebalances.
- Produce-consume flow and partition key behavior.
- Delivery semantics: at-most-once, at-least-once, and effectively-once within supported transaction boundaries.
- Configure acknowledgements, retries, idempotent producers, dead-letter handling, and consumer lag monitoring.
- Database plus Kafka consistency: use a transactional outbox rather than an unreliable dual write.
- Spring Kafka should configure producer/consumer timeouts and error behavior explicitly.

Related guides: [Kafka](kafka.md), [Kafka complete guide](../complete/15-kafka.md).

## 14. RabbitMQ and Kafka

### RabbitMQ building blocks

- Exchanges, queues, bindings, routing keys, acknowledgements, consumers, and dead-letter exchanges.
- Suitable for message routing and work queues.

### Kafka versus RabbitMQ

- Kafka is a durable partitioned event log optimized for replay and fan-out.
- RabbitMQ is a broker-oriented router optimized for queue/work-distribution patterns.
- Choose based on replay, ordering, routing, throughput, retention, and operational requirements.

Related guide: [Kafka](kafka.md).

## 15. Microservices and distributed systems

- Decompose by business capability and bounded context, not technical classes alone.
- Communication choices: synchronous REST/RPC and asynchronous messaging.
- Patterns: API gateway, BFF, service discovery, circuit breaker, retry, bulkhead, rate limiting, outbox, inbox, saga, CQRS, and event sourcing.
- Saga example: create order, reserve inventory, process payment, and compensate completed steps.
- Idempotency is required for retries and duplicate delivery.
- CAP is a trade-off description for distributed operation during partitions; do not reduce all consistency decisions to a single theorem.
- ACID, isolation, strong consistency, and eventual consistency describe different levels and scopes.
- REST APIs need timeouts, cancellation, correlation IDs, metrics, and tracing.

Related guides: [Microservices](microservices.md), [System Design](system-design.md), [Observability](observability.md).

## 16. SQL — 20 core interview queries

1. Filter and sort records.
2. Return the highest salary.
3. Return the second-highest distinct salary.
4. Return the Nth-highest distinct salary.
5. Return the highest-paid employee per department.
6. Calculate average salary per department.
7. Find departments with more than five employees.
8. Find employees above their department average.
9. Find employees without a department.
10. Find customers with no orders.
11. Calculate customer lifetime order value.
12. Find the latest order for each customer.
13. Calculate a running order total.
14. Find duplicate names within each department.
15. Delete duplicates while retaining the smallest ID.
16. Join orders and items.
17. Calculate monthly revenue.
18. Find the top three salaries per department.
19. Perform a conditional inventory decrement.
20. Implement keyset pagination.

Review SQL performance: indexes, query plans, join order, cardinality, window functions, transactions, locking, and avoiding pagination by offset for deep pages.

Related guides: [SQL & JDBC](sql-jdbc.md), [Databases complete guide](../complete/01-databases-sql-postgresql.md).

## 17. Java — 30 coding interview programs

1. First non-repeating character.
2. Longest substring without repeated characters.
3. Palindrome check.
4. Anagram check.
5. Character frequency.
6. Remove duplicate characters.
7. Reverse words.
8. Second-highest distinct number.
9. Two Sum.
10. Missing number in `0..n`.
11. Merge sorted arrays.
12. Binary search.
13. Maximum subarray sum.
14. Move zeros to the end.
15. Valid parentheses.
16. Reverse a linked list.
17. Detect a linked-list cycle.
18. Fibonacci.
19. Factorial.
20. Prime check.
21. Sort employees.
22. Highest paid employee per department.
23. Flatten nested skills.
24. Partition even and odd values.
25. Find duplicates.
26. Count employees per department.
27. Lazy thread-safe singleton.
28. Thread-safe counter.
29. Producer-consumer implementation.
30. Combine asynchronous calls.

Related guide: [Coding Practice](coding-practice.md).

## 18. Design patterns

- Singleton implementations and their publication and testability trade-offs.
- Factory versus Strategy versus Template Method.
- Creational: Singleton, Factory Method, Simple Factory, Abstract Factory, Builder, and Prototype.
- Structural: Adapter, Decorator, Proxy, Facade, Composite, and Bridge.
- Behavioral: Strategy, Observer/Publish-Subscribe, Template Method, Chain of Responsibility, Command, State, and Iterator.
- State the problem, participants, runtime behavior, trade-offs, and an example before naming a pattern.

Related guide: [Design Patterns](../complete/02-design-patterns.md).

## 19. System design, performance, and deployment

- Repeatable method: clarify requirements, define API and data, estimate scale, identify bottlenecks, propose architecture, discuss consistency, and close with observability and failure handling.
- Order Management HLD example: client, API gateway, Order Service, inventory, payment, database, event broker, saga coordinator/workflow, cache, and observability.
- Caching: cache-aside, TTL, invalidation, stampede prevention, and distributed cache concerns.
- Performance diagnosis: CPU, heap, GC, threads, I/O, lock contention, SQL, queue depth, and latency percentiles.
- JVM memory and GC: heap and non-heap regions, allocation, pause behavior, and heap/GC diagnostics.
- Docker and Kubernetes: images, containers, pods, Services, Deployments, probes, resources, Secrets, and scaling.

Related guides: [System Design](system-design.md), [JVM Memory](jvm-memory.md), [Docker & Kubernetes](docker-kubernetes.md).

## 20. Senior interview checklist

- Answer structure: restate the problem, constraints, approach, mechanism, trade-offs, failure mode, and verification.
- Rehearse database plus Kafka consistency.
- Rehearse reservation of the last inventory item.
- Rehearse N+1 query diagnosis and remediation.
- Verify design decisions with data, tests, metrics, and operational runbooks.
- Final self-assessment: can you explain why, not only how?

## 21. Testing strategy

- Unit tests focus on pure behavior and domain rules.
- Spring slice tests cover one integration boundary at a time.
- Integration tests verify migrations, transactions, SQL, messaging, serialization, and external protocols.
- Contract tests protect producer/consumer compatibility.
- Test failure, timeout, retry, rollback, duplicate delivery, and concurrent access paths.

Related guide: [Testing](testing.md).

## 22. Build, dependencies, and configuration

- Use Maven or Gradle with reproducible, explicitly managed dependency versions.
- Lock plugin and platform compatibility for CI builds.
- Separate build-time configuration from runtime external configuration.
- Validate configuration with typed properties and startup checks.
- Use secrets managers and never log credentials.

Related guide: [Build & CI/CD](build-cicd.md).

## 23. Spring Boot production checklist

- Liveness and readiness probes have different meanings.
- Graceful shutdown and container termination budgets must be coordinated.
- Actuator endpoints must be secured and sensitive details restricted.
- Configure bounded pools and HTTP/server timeouts.
- Restrict logging; capture correlation and trace identifiers.
- Include metrics for traffic, errors, latency, saturation, queue depth, and downstream dependencies.
- Test startup, failure, rollback, and recovery scenarios.

Related guides: [Spring & Spring Boot](spring-boot.md), [Observability](observability.md), [OpenTelemetry](opentelemetry-spring-boot.md).

## 24. JVM and garbage collection essentials

- Different garbage collectors trade throughput, pause time, footprint, and complexity.
- Diagnose from application metrics and GC/heap evidence, not assumptions.
- Heap size, container limits, object lifetime, allocation rate, and GC logs interact.
- Capture thread dumps only with appropriate operational safeguards and correlate them with request/queue behavior.

Related guides: [JVM Memory](jvm-memory.md), [Practical Java Memory Guide](java-memory-guide.md).

## 25. Senior-level production scenarios

- Database outage: fail safely, set timeouts, use circuit breakers and read-only fallbacks where valid.
- Kafka outage: stop or bound retries, preserve outbox records, and monitor lag/partitions.
- Duplicate events: make handlers idempotent and reconcile with database constraints.
- Slow downstream service: isolate threads/connections and apply bulkheads and budgets.
- Last inventory item: use an atomic conditional update or database locking, and prevent overselling.
- N+1: inspect SQL, reduce fetch graphs, use joins/projections/batching, and test under realistic data.

## Suggested study habits

- Read one topic area, explain it aloud, implement a minimal example, and add one failure scenario.
- Re-solve the 30 coding problems without looking at the answer.
- Write and execute the 20 SQL queries with realistic data.
- Build the Employee MVC API and the Order Management architecture progressively.
- Revisit weak areas using a schedule: core Java, Spring/data, messaging, distributed systems, then system design.

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
