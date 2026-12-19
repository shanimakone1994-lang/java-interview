# 17. Microservices

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. Saga pattern
A Saga coordinates a business workflow across services using local transactions rather than a single distributed ACID transaction. Each step has a local commit and, for compensation, an action that reverses or cancels the earlier step semantically. The Saga can be orchestrated by a workflow engine or implemented through service choreography based on events. Its purpose is to preserve application-level consistency while accepting that intermediate states may be visible.

**Mechanism / example:** Reserve inventory, charge payment, create order, and compensate inventory/payment if a later step fails.

**Depth:** Junior: explain local steps and compensation. Middle: design an order Saga. Senior: handle timeouts, duplicate events, and idempotency.

**Pitfalls / follow-up:** Compensation cannot always restore the original state; model customer-visible reversals and external side effects explicitly.

## 2. Choreography vs orchestration
Choreography distributes workflow behavior: services publish events and independently react, reducing a central dependency. Orchestration uses a coordinator or workflow engine that explicitly directs steps and tracks state. Choreography offers loose coupling and local autonomy but can make overall flow harder to trace. Orchestration is easier to visualize and control but can become a stateful central service or bottleneck.

**Mechanism / trade-off:** Event choreography suits independent reactions, while an order workflow engine is clearer for long-running branches and compensations.

**Depth:** Junior: distinguish event and controller. Middle: draw one workflow. Senior: compare observability and ownership.

**Pitfalls / follow-up:** A central orchestrator does not remove eventual consistency, and choreography can create cyclic hidden dependencies.

## 3. Distributed transactions
A distributed transaction spanning multiple independently owned databases is expensive and generally reduces autonomy and availability. A practical architecture uses local ACID transactions inside services and cross-service consistency patterns such as Sagas, outboxes, idempotency, and reconciliation. The system should choose the exact consistency model for each operation rather than claiming global atomicity. Inter-service calls and message delivery may fail independently, so business state must survive partial completion.

**Mechanism / trade-off:** Local database commit plus an outbox is usually safer than holding locks across services. A Saga coordinates semantics after commits.

**Depth:** Junior: prefer local transactions. Middle: explain outbox/Saga. Senior: quantify consistency and recovery.

**Pitfalls / follow-up:** An XA transaction can add lock duration and a coordinator failure mode; it is not a universal solution.

## 4. Compensating transactions
A compensating transaction performs a semantic action that cancels or reverses an earlier completed action in a distributed workflow. It may be `refund`, `release reservation`, or `cancel shipment` rather than an exact database rollback. Compensation must be idempotent because retries and duplicate events are likely. The system should persist compensation status and exceptions so operators or automation can recover a partially completed workflow.

**Mechanism / example:** Payment capture is compensated by an equivalent refund when order finalization fails.

**Depth:** Junior: define compensation. Middle: implement idempotent reverse steps. Senior: handle external systems and no exact undo.

**Pitfalls / follow-up:** A compensating action can fail, so workflows need retry, escalation, and reconciliation states.

## 5. Circuit Breaker
A circuit breaker prevents repeated calls to a dependency that is failing or degraded. In the closed state calls run normally, an open state fails calls immediately or applies fallback behavior, and a half-open state permits limited probes. This protects threads and downstream capacity while giving the dependency time to recover. Thresholds should be based on observed failures and traffic, not arbitrary constants alone.

**Mechanism / trade-off:** After enough errors or slow responses, open the circuit. Use half-open calls to test recovery and close only after a reliable sample.

**Depth:** Junior: states and purpose. Middle: configure thresholds and fallback. Senior: coordinate bulkheads and distributed recovery.

**Pitfalls / follow-up:** A circuit breaker can hide failures if fallback data is stale or if all instances share the same bad state.

## 6. Circuit states
The closed state routes calls normally and accumulates success/failure metrics. Opening occurs after a configurable failure threshold or slow-call proportion, causing fast failures or fallback behavior. The half-open state permits a small number of probes before deciding whether the dependency is healthy again. State transitions must also consider minimum volume and rolling windows to avoid reacting to a tiny sample.

**Mechanism / trade-off:** A probe success closes the circuit gradually, while repeated probe failure returns it to open with a delay.

**Depth:** Junior: describe three states. Middle: tune thresholds. Senior: coordinate regional, per-host, and tenant behavior.

**Pitfalls / follow-up:** Local-only breaker state can diverge across instances and should be observable by metrics.

## 7. Service Discovery
Service discovery maintains a mapping from logical service names to currently available network locations. Instances register themselves or are registered by deployment infrastructure, and clients or gateways resolve healthy addresses. Health checks and metadata prevent stale routing, but propagation delay remains. Discovery can be client-side or platform-side depending on architecture.

**Mechanism / trade-off:** A registry plus health check supports dynamic DNS; Kubernetes Services provide platform routing and endpoint selection.

**Depth:** Junior: map name to instance. Middle: discuss health and client/server discovery. Senior: plan partition, cache, and stale-endpoint behavior.

**Pitfalls / follow-up:** Discovery alone does not solve load balancing, idempotency, or network partitions.

## 8. Client vs server discovery
Client-side discovery lets the caller retrieve instances and choose one using a local load-balancing policy. Server-side discovery sends calls to a gateway or platform load balancer that performs registry and routing. Client-side discovery can expose fewer network hops but adds complexity and library dependency to each service. Server-side discovery centralizes policy but creates a route and control-plane dependency.

**Mechanism / trade-off:** Kubernetes Service routing is server/platform-side, while an application registry client may implement client-side balancing.

**Depth:** Junior: explain two models. Middle: compare coupling. Senior: evaluate control plane and failure domains.

**Pitfalls / follow-up:** Caching stale discovery results can route traffic to unhealthy instances until TTL or health updates arrive.

## 9. API Gateway
An API Gateway is a controlled entry point that can handle routing, TLS termination, authentication, rate limiting, and cross-cutting protocol concerns. It centralizes public API policy while internal services remain responsible for business logic. A gateway can aggregate or transform responses but should avoid becoming a dense orchestration layer. Scalability and availability of the gateway become critical because every external request may depend on it.

**Mechanism / trade-off:** Route `/orders` to the order service and enforce JWT validation once. Keep transaction or domain orchestration in a service or workflow.

**Depth:** Junior: routing and auth. Middle: policy and aggregation. Senior: high availability and ownership boundaries.

**Pitfalls / follow-up:** Gateway aggregation can create latency fan-out, coupling, and a single deployment bottleneck.

### Practical example: route two Spring services through one gateway

A local development setup can run a User service on port `8081`, an Order service on `8082`, and a Spring Cloud Gateway on `8080`. The client calls only the gateway; path predicates route each request to the matching service. For example, `/users/**` goes to User service and `/orders/**` goes to Order service. The services can expose their own REST controllers, while the gateway owns ingress routing and cross-cutting filters.

For Spring Boot applications, Spring Cloud Gateway is the current Spring-native gateway option. Select a Spring Cloud release train compatible with the project's Spring Boot version and import its dependency-management BOM; do not copy arbitrary Spring Cloud versions into a Boot project. The following is a minimal local-routing example using the WebFlux gateway starter and `application.yml`:

```yaml
server:
  port: 8080

spring:
  cloud:
    gateway:
      routes:
        - id: user-service
          uri: http://localhost:8081
          predicates:
            - Path=/users/**
        - id: order-service
          uri: http://localhost:8082
          predicates:
            - Path=/orders/**
```

Run the three applications with their own configured ports, then test `GET http://localhost:8080/users` and `GET http://localhost:8080/orders`. The gateway forwards the original path by default; add an explicit `StripPrefix` or `RewritePath` filter only if the downstream service expects a different path. In production, replace fixed local URLs with service discovery or platform routing, configure timeouts and bounded retries intentionally, and expose health and route metrics.

The gateway can apply authentication, rate limiting, request/response headers, observability, and error mapping through filters. This does not eliminate service-level authorization: downstream services should still enforce access to their own resources, especially when they can be reached through internal paths other than the public gateway. Avoid logging credentials, bearer tokens, or sensitive payloads.

Netflix Zuul 1, `@EnableZuulProxy`, Ribbon, and Hystrix are legacy Spring Cloud-era technologies and should be treated as historical context rather than a new-project recipe. Modern designs generally use Spring Cloud Gateway and dedicated, maintained resilience components. Do not copy the PDF's `@EnableZuulProxy` setup or assume Ribbon/Hystrix are automatically present in current Spring Boot projects.

### Gateway overview image

![API Gateway overview illustration](../../assets/images/api-gateway-pdf/gateway-overview.png)

### User Service setup

#### Project structure

![User Service project structure](../../assets/images/api-gateway-pdf/user-service-project-structure.png)

![User Service project files](../../assets/images/api-gateway-pdf/user-service-project-files.png)

#### Application and controller

![User Service Spring Boot application class](../../assets/images/api-gateway-pdf/user-service-application-class.png)

![User Service REST controller](../../assets/images/api-gateway-pdf/user-service-controller.png)

#### Configuration and dependencies

![User Service application configuration](../../assets/images/api-gateway-pdf/user-service-configuration.png)

![User Service Maven dependencies](../../assets/images/api-gateway-pdf/user-service-dependencies.png)

### Order Service setup

#### Project structure and application

![Order Service project structure](../../assets/images/api-gateway-pdf/order-service-project-structure.png)

![Order Service Spring Boot application class](../../assets/images/api-gateway-pdf/order-service-application-class.png)

#### Controller and configuration

![Order Service REST controller](../../assets/images/api-gateway-pdf/order-service-controller.png)

![Order Service application configuration](../../assets/images/api-gateway-pdf/order-service-configuration.png)

#### Dependencies

![Order Service Maven dependencies](../../assets/images/api-gateway-pdf/order-service-dependencies.png)

### API Gateway implementation

#### Application class

![API Gateway Spring Boot application class](../../assets/images/api-gateway-pdf/gateway-application-class.png)

![API Gateway project implementation](../../assets/images/api-gateway-pdf/gateway-project-implementation.png)

#### Route configuration and dependencies

![API Gateway route configuration](../../assets/images/api-gateway-pdf/gateway-route-configuration.png)

![API Gateway Maven dependencies](../../assets/images/api-gateway-pdf/gateway-dependencies.png)

### Run and test the services

![Local service startup and gateway test instructions](../../assets/images/api-gateway-pdf/service-startup-and-testing.png)

## 10. Sharding
Sharding divides a dataset or workload across multiple independent storage or compute units. It improves capacity and isolates hot subsets, but it creates cross-shard routing, rebalancing, and transaction complexity. A shard key should match common access patterns and distribute load evenly. Poor shard selection can concentrate traffic or make cross-service queries expensive.

**Mechanism / example:** Partition customers by tenant or region and route both data and requests to one shard.

**Depth:** Junior: explain partitioning. Middle: select shard key. Senior: rebalance and cross-shard data.

**Pitfalls / follow-up:** A tenant ID can be an excellent key unless one tenant becomes a hot partition.

## 11. Sharding vs partitioning
Partitioning generally means dividing data within a database or storage system into manageable sets, while sharding usually means distributing those partitions across separate nodes. The terms overlap and are sometimes used interchangeably. The important distinction is whether a split remains inside one logical database or becomes separately managed infrastructure. A sharded design adds routing, failover, and operational complexity.

**Mechanism / trade-off:** Table partitioning can improve SQL maintenance on one server, while sharding places rows across many servers.

**Depth:** Junior: divide data. Middle: compare scope. Senior: reason about query and consistency boundaries.

**Pitfalls / follow-up:** Do not choose sharding solely for scale before indexing, caching, and vertical capacity are exhausted.

## 12. Horizontal scaling
Horizontal scaling adds instances to distribute load and remove single-instance availability risk. Stateless services scale easily when session, locks, and durable state are externalized. Stateful components require partitioning, replication, or careful instance affinity. Load balancers, health checks, and backpressure determine whether additional capacity converts into improved throughput.

**Mechanism / trade-off:** Five stateless replicas behind a load balancer can share traffic, but a shared database may become the bottleneck.

**Depth:** Junior: add instances. Middle: externalize state. Senior: identify and scale bottlenecks.

**Pitfalls / follow-up:** More replicas can increase database, cache, and coordination load faster than application throughput.

## 13. Database per Service
The database-per-service pattern gives each service exclusive ownership of its schema and data. Other services use APIs or events rather than querying internal tables directly. This reduces schema coupling and aligns data ownership with deployment and team boundaries. It also prevents cross-service SQL transactions and requires explicit integration and consistency patterns.

**Mechanism / trade-off:** Order and inventory databases remain separate, with events and APIs coordinating workflow.

**Depth:** Junior: isolate storage. Middle: explain integration patterns. Senior: handle migrations and cross-domain reporting.

**Pitfalls / follow-up:** Service ownership is social and architectural; shared credentials or direct table access breaks it.

## 14. Shared database problems
A shared database couples service schemas and deployment timing, so one migration can break multiple applications. It also exposes internal data relationships and makes ownership unclear. Transactions across services can become distributed or silently bypass the intended service boundary. The pattern may be pragmatic for a legacy monolith but becomes fragile as independent teams grow.

**Mechanism / trade-off:** Shared SQL is easy for reads but obscures business ownership and can create lock contention.

**Depth:** Junior: identify coupling. Middle: propose database ownership. Senior: migrate incrementally with strangler patterns.

**Pitfalls / follow-up:** Replicating a shared database still preserves many coupling and consistency problems.

## 15. Communication
Synchronous REST or RPC communication is suitable for queries that require an immediate response. Asynchronous events are appropriate for notifications and workflows that tolerate eventual delivery and processing. Protocol choice should consider latency, payload, ordering, retries, and schema evolution. The transport should not determine the ownership or consistency boundary.

**Mechanism / trade-off:** REST returns order status immediately, while a Kafka event can trigger inventory, analytics, and notifications independently.

**Depth:** Junior: sync versus async. Middle: define API and event contracts. Senior: manage schema compatibility and delivery guarantees.

**Pitfalls / follow-up:** Mixing direct synchronous chains and asynchronous events can create unclear failure semantics.

## 16. Sync vs async
Synchronous communication gives the caller a response immediately and is easier to reason about, but it adds latency and coupling to dependency availability. Asynchronous communication buffers work and allows services to scale independently, but it adds retries, ordering, duplicate handling, and eventual consistency. A hybrid architecture commonly uses sync for user-critical reads and async for side effects. The interview answer should state the failure semantics, not merely the transport.

**Mechanism / trade-off:** Checkout can synchronously validate inventory and reserve it, then publish an asynchronous order event.

**Depth:** Junior: compare immediacy. Middle: discuss availability and retries. Senior: define SLO and consistency model.

**Pitfalls / follow-up:** Async does not guarantee exactly-once delivery or eliminate timeouts.

## 17. Fault tolerance
Fault tolerance combines timeouts, retries, bulkheads, circuit breakers, fallbacks, rate limits, and graceful degradation. It assumes dependencies will fail partially and that the caller should avoid amplifying failure. Every timeout and retry must fit within an end-to-end deadline and preserve idempotency. Metrics should show when a fallback is active and whether user-visible functionality is degraded.

**Mechanism / example:** A profile service times out after 200 ms, rejects excess queue work, and shows cached basic profile data.

**Depth:** Junior: list patterns. Middle: implement bounded retries. Senior: simulate partitions and overload.

**Pitfalls / follow-up:** Retrying every failure can multiply load and turn a partial outage into a full one.

## 18. Bulkhead
A bulkhead isolates resource pools so one dependency or workload cannot consume all threads, connections, or queues. It is similar to compartments in a ship: containment limits blast radius. Thread or semaphore pools can separate critical and non-critical work. The isolation must be backed by capacity planning or it will simply move the bottleneck.

**Mechanism / trade-off:** Separate payment and catalog HTTP client pools prevent catalog latency from exhausting payment capacity.

**Depth:** Junior: isolate resources. Middle: configure pools. Senior: combine bulkheads with concurrency and admission control.

**Pitfalls / follow-up:** Too many tiny pools can fragment capacity and leave important work underutilized.

## 19. Retry pattern
Retries repeat a failed operation only when the failure is transient and repeating is safe. The caller should define a maximum attempt count, deadline, and retry classification. Database and HTTP status codes indicate which failures are retryable, while validation or authorization failures should not be retried. Idempotency keys or unique event IDs prevent duplicate external effects.

**Mechanism / example:** Retry connection timeout with exponential backoff, but do not retry `400 Bad Request` or `401 Unauthorized`.

**Depth:** Junior: bounded retry. Middle: classify failures. Senior: end-to-end budgets and idempotency.

**Pitfalls / follow-up:** Retrying under a circuit-open state simply wastes capacity unless fallback is used.

## 20. Exponential backoff
Exponential backoff increases delay between retries, for example 100 ms, 200 ms, 400 ms. Jitter adds random variation so many clients do not retry in synchronized waves. The retry policy should stop after a total deadline or attempt limit. Backoff improves recovery but does not make a permanent failure transient.

**Mechanism / trade-off:** Full jitter can reduce peak load but makes exact timing less predictable. Tests and metrics should verify the retry schedule.

**Depth:** Junior: increasing delay. Middle: jitter and caps. Senior: distribute retry budgets and coordinate circuit breakers.

**Pitfalls / follow-up:** The delay between retries can exceed the caller deadline and still cause duplicated work.

## 21. Distributed monitoring
Distributed monitoring combines metrics, logs, traces, dashboards, alerts, and correlation IDs across services. Metrics show aggregate health, logs explain individual events, and traces show request paths and latency. The system should define SLOs and tags that permit useful debugging without leaking sensitive data. Centralization reduces noise but ingestion and cardinality require governance.

**Mechanism / trade-off:** RED metrics cover rate, errors, and duration; distributed traces reveal the slow dependency.

**Depth:** Junior: collect logs and metrics. Middle: correlate IDs and traces. Senior: manage cardinality and SLOs.

**Pitfalls / follow-up:** High-cardinality labels such as raw user IDs can increase cost and expose sensitive identifiers.

## 22. Distributed tracing
Distributed tracing propagates a trace context across process and service boundaries. Each service contributes spans for local work and downstream calls, allowing operators to see a request timeline. Sampling controls storage cost, and context propagation must cover synchronous HTTP, messaging, and scheduled jobs. Tracing complements rather than replaces structured logs and metrics.

**Mechanism / example:** Traceparent headers carry trace and span identifiers through a gateway and order/payment services.

**Depth:** Junior: explain spans. Middle: propagate and sample. Senior: preserve baggage policy and correlation.

**Pitfalls / follow-up:** Tracing can omit failures or work in queues if context propagation is dropped at a message boundary.

## 23. Authentication and authorization
Authentication establishes who or what is making the request, while authorization decides whether that identity may perform an operation. API gateways commonly validate external identity and issue or forward short-lived tokens, while services apply resource-level authorization. Workload identities and mutual TLS secure service-to-service traffic. Secrets and tokens should be short-lived and never logged or forwarded unnecessarily.

**Mechanism / trade-off:** A JWT or OAuth token carries user claims, but services must validate issuer, audience, expiry, and signature. Database ownership checks may still be required.

**Depth:** Junior: 401 versus 403. Middle: OAuth/OIDC and scopes. Senior: workload identity and policy federation.

**Pitfalls / follow-up:** Gateway-only authorization leaves internal APIs vulnerable if trust boundaries are bypassed.

## 24. Strangler Fig
The Strangler Fig pattern incrementally redirects traffic from a legacy system to replacement components. It starts with a routing seam or facade and moves one capability at a time. Parallel runs or shadow traffic can validate behavior before cutover. The pattern reduces big-bang migration risk but requires both old and new systems to coexist for a period.

**Mechanism / example:** Route new `/orders` APIs to a service while legacy `/customers` remains in the monolith.

**Depth:** Junior: explain incremental migration. Middle: define seam and shadow. Senior: reconcile data and rollback.

**Pitfalls / follow-up:** Dual-write and shared-database migrations can create data divergence; use clear ownership and reconciliation.

## 25. Test microservices
Microservice testing should include unit tests, contract tests, focused integration tests, and a limited set of end-to-end journeys. Contract tests protect service APIs and event schemas without requiring all services to run together. Integration tests verify real databases, brokers, and network behavior. Fault-injection tests validate timeouts, retries, and degraded fallback states.

**Mechanism / trade-off:** Consumer-driven contracts catch incompatible API changes early, while Testcontainers validate infrastructure behavior.

**Depth:** Junior: test small units. Middle: add contracts and integration. Senior: chaos and performance testing.

**Pitfalls / follow-up:** A broad end-to-end suite is expensive and can fail on unrelated infrastructure rather than the feature under test.

## 26. Orchestration tools
Orchestration tools deploy, schedule, scale, and recover application workloads. Kubernetes manages containers and services at a cluster level, Docker Compose is useful for local multi-container environments, and workflow engines coordinate business processes. Cloud-managed alternatives such as ECS or serverless platforms provide different abstractions. The tool should match lifecycle, team skill, and the application's operational requirements.

**Mechanism / trade-off:** Kubernetes provides deployment, scaling, and discovery but adds control-plane complexity. Docker Compose is simpler but not a production scheduler.

**Depth:** Junior: list tools. Middle: explain deployment unit. Senior: compare control planes and failure domains.

**Pitfalls / follow-up:** Orchestrating containers does not automatically secure or monitor application dependencies.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
