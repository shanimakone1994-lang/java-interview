# Java System Design

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. How do you start a system-design interview?

Clarify users, operations, scale, latency, availability, consistency, security, and success criteria. Define the smallest architecture that can meet the requirements.

## 2. What is horizontal versus vertical scaling?

Horizontal scaling adds instances. Vertical scaling adds resources to an instance. Horizontal scaling improves resilience and capacity but adds distributed-system complexity.

## 3. What is load balancing?

A load balancer distributes requests across instances using health, capacity, and routing policy. It is a key availability and scale component.

## 4. What is caching strategy?

Cache-aside, read-through, write-through, and write-behind differ in who owns the cache and how writes propagate. Each has consistency and failure trade-offs.

## 5. What is sharding?

Sharding partitions data across independent nodes. It improves capacity but complicates cross-shard queries, rebalancing, and transactions.

## 6. What is a message queue useful for?

Queues decouple producers and consumers and absorb bursts. At-most-once, at-least-once, ordering, and duplicate handling must be selected explicitly.

## 7. How do you handle an unavailable dependency?

Use timeouts, retries with backoff and jitter, circuit breakers, bulkheads, caches, and a documented degraded mode.

## Architecture building blocks to recognize

| Building block | Main purpose | Design question to ask |
|---|---|---|
| CDN | Serve cacheable static or edge content close to users | What is the cache key, freshness policy, and invalidation path? |
| Queue / pub-sub | Buffer work or distribute events to consumers | Is delivery at-most-once or at-least-once, and how are duplicates handled? A queue and a broadcast topic have different consumer semantics. |
| API gateway | Centralize ingress routing and cross-cutting policy | Which checks belong at ingress, and which must be repeated by services? |
| Consistent hashing | Map keys to nodes while limiting remapping when membership changes | How are virtual nodes, hot keys, replication, and rebalancing handled? |
| Rate limiting | Bound requests by client, tenant, or resource | Which algorithm and shared state preserve the intended quota across instances? |
| Autoscaling | Adjust instance capacity in response to demand | Which signal predicts saturation, and can dependencies scale with the service? |

These are not substitutes for capacity planning: adding instances can move the bottleneck to a database, connection pool, queue, or downstream API.

## Production scenario practice

Use these as short architecture drills. State the first measurements and containment steps before proposing a redesign.

- Latency rises sharply after a deployment: compare request percentiles, traces, resource saturation, and the changed dependency path; see [observability](observability.md) and [SQL/JDBC](sql-jdbc.md).
- A dependency outage cascades through callers: discuss bounded timeouts, retries with jitter, circuit breakers, bulkheads, and degraded responses; see [microservices](microservices.md).
- Traffic spikes well above baseline: estimate capacity, queueing, rate limits, autoscaling delay, and downstream limits.
- The database pool is saturated: distinguish connection wait from query time and inspect active/idle/pending connections before changing pool size; see [SQL/JDBC](sql-jdbc.md).
- Retries create duplicate payments or records: design idempotency keys, atomic persistence, and a stable retry response; see [REST/HTTP](rest-http.md).
- A release must have no visible downtime: plan readiness checks, rolling capacity, backward-compatible schema changes, and rollback criteria; see [Docker/Kubernetes](docker-kubernetes.md).
- A workflow partially commits across services: define local transactions, outbox/events, idempotent handlers, compensation, and reconciliation; see [microservices](microservices.md).
- Consumers fall behind producers: measure lag and processing time, then consider partition parallelism, bounded work, backpressure, and poison-message handling; see [Kafka](kafka.md).
- Users report intermittent failures with sparse logs: correlate request IDs and distributed traces with structured logs and service-level metrics; see [observability](observability.md).
- A third-party API times out: cap timeouts and concurrency, avoid retry amplification, and define cache/fallback behavior with freshness limits.
- A query becomes slow after deployment: compare the previous and current plans, row estimates versus actuals, changed indexes, lock waits, and parameter distributions; see [SQL/JDBC](sql-jdbc.md).
- A cache is added to a high-traffic path: define keys, freshness, invalidation, stampede protection, and behavior during cache failure before selecting a cache-aside or write-through approach.
- Events are processed more than once: make consumers idempotent and coordinate state changes with message offsets or an outbox/inbox strategy; see [Kafka](kafka.md).
- Service-to-service traffic must be secured: use workload identity, TLS, scoped authorization, and secret rotation; see [microservices](microservices.md).
- Configuration must change without a restart: distinguish dynamic configuration from startup-only properties, define validation and rollout/rollback behavior, and avoid exposing secrets in logs.
- Health checks pass but users see failures: separate liveness from readiness and verify critical dependencies, queue saturation, and request-level SLOs; see [Docker/Kubernetes](docker-kubernetes.md).
- Choosing critical-service metrics: track request rate, error rate, latency percentiles, saturation, queue lag, pool waits, and business outcomes with bounded labels; see [observability](observability.md).
- An endpoint needs rate limiting: define the quota key, burst behavior, distributed coordination, and a clear 429/retry contract; see [REST/HTTP](rest-http.md).

## 8. How do you design for data consistency?

Choose transaction boundaries and consistency requirements per workflow. Use local transactions, idempotency, outbox patterns, Sagas, or compensations instead of pretending a distributed transaction is free.

**Follow-up:** Sketch a URL shortener or notification platform and explain the first bottleneck you would remove.

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
