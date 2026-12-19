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

## 8. How do you design for data consistency?

Choose transaction boundaries and consistency requirements per workflow. Use local transactions, idempotency, outbox patterns, Sagas, or compensations instead of pretending a distributed transaction is free.

**Follow-up:** Sketch a URL shortener or notification platform and explain the first bottleneck you would remove.

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
