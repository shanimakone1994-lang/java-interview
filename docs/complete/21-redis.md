# 21. Redis

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## Visual overview

![Redis cache-aside architecture](../../assets/diagrams/redis-cache-flow.svg)

### Simple mental model

Redis is a **fast temporary memory** used to reduce database work:

1. The Java application asks Redis first.
2. A hit is returned immediately.
3. A miss reads PostgreSQL.
4. The result is stored in Redis with a TTL.
5. Database writes invalidate or update the matching cache key.

```java
String key = "customer:" + id;
String cached = redisTemplate.opsForValue().get(key);

if (cached != null) {
    return objectMapper.readValue(cached, Customer.class);
}

Customer customer = customerRepository.findById(id).orElseThrow();
redisTemplate.opsForValue().set(
    key,
    objectMapper.writeValueAsString(customer),
    Duration.ofMinutes(10)
);
return customer;
```

## 1. What is Redis and why is it fast with a single-threaded model?

Redis is an in-memory key-value server whose main command loop serves requests from memory and optimized data structures rather than repeatedly reading a disk database. The main event loop reduces lock contention and context switching for ordinary commands, which helps sustain low latency and high throughput. Redis operations are therefore usually described as fast and deterministic in duration, although a large or blocking command can delay every later command. Persistence, networking, cluster operations, and some I/O-related work may use additional threads, so “single-threaded” mainly describes command execution. The practical interview answer is that in-memory access and an event-driven command loop explain much of the speed, not that Redis has no concurrency at all.

**Mechanism / trade-off:** A `GET` or `INCR` is handled quickly in memory, while `LRANGE` over a million elements can become a latency spike. Measure `latency` and `SLOWLOG`, and keep hot commands bounded.

**Depth:** Junior: explain in-memory data plus an event loop. Middle: compare command latency, persistence, and thread models. Senior: reason about tail latency, CPU saturation, and large-key/network-cost attacks.

**Pitfalls / follow-up:** Do not claim every Redis process operation is single-threaded or assume that high throughput alone prevents hot-key and blocking-command problems.

## 2. What are the core data structures in Redis and their use cases?

Redis Strings hold serialized values or numeric counters and are useful for cache entries, feature flags, and atomic increments. Lists represent ordered sequences and can implement simple queues or recent-item buffers, while Sets provide unordered unique membership. Sorted Sets attach a score to each member, enabling rankings and sliding windows, and Hashes store field/value maps within one logical key. The appropriate structure should be chosen for the operations the application actually needs, because encoding a domain object as the wrong structure can produce expensive application-side scans.

**Mechanism / example:** `HSET account:42 name Ada status active` is natural for field updates, while `ZADD leaderboard 1200 ada` supports ordered ranking. Counters use `INCR`, and unique-device counts may use a Set or an approximate structure.

**Depth:** Junior: name structures and typical uses. Middle: explain encoding and atomic command behavior. Senior: estimate memory, command cost, and cross-key operations under cluster constraints.

**Pitfalls / follow-up:** Avoid treating Redis Lists as durable task queues without acknowledgements, retries, visibility, and dead-letter handling.

## 3. When use HyperLogLog, Bitmap, Geo, and Bloom Filter?

HyperLogLog estimates the cardinality of a large set, so it is suitable for approximate unique-visitor counts where a small probabilistic error is acceptable. A Bitmap stores bits and is efficient for per-user daily activity or compact flag sets, but it depends on stable integer identifiers or a documented mapping. Redis Geo data stores longitude and latitude using sorted-set internals and supports radius or position-based queries. Bloom filters are usually added through a module or ecosystem implementation and answer whether a value might exist, trading false positives for substantially less memory.

**Mechanism / trade-off:** HyperLogLog has near-constant memory but cannot return the original members. Bloom filters reject definite misses and may false-positive; neither replaces an exact set when correctness is required.

**Depth:** Junior: recognize the data structure. Middle: choose by memory and accuracy needs. Senior: define false-positive rate, cardinality guarantees, sharding, and operational maturity.

**Pitfalls / follow-up:** Do not use approximate structures for billing, authentication, or legally significant counts without an exact source of truth.

## 4. How do TTL, expiration, and eviction work?

TTL is a key-lifetime setting that can remove a key after a fixed duration or after a period of inactivity depending on whether an absolute or sliding-expiration API is used. Redis lazily removes some expired keys when accessed and periodically samples other keys in the background, so a key may remain logically expired before memory is reclaimed. Eviction becomes relevant when Redis reaches its memory limit and chooses which resident keys to remove according to the configured policy. This means TTL and eviction are separate controls: TTL defines intended lifetime, while eviction is a pressure-response mechanism that may discard entries earlier than desired.

**Mechanism / example:** `SET session:1 value EX 900` expires the key in 900 seconds. Policies such as volatile-LRU or allkeys-LRU change the candidate pool and therefore the cache's failure mode.

**Depth:** Junior: explain TTL and lazy expiration. Middle: discuss eviction policies and memory pressure. Senior: combine TTL jitter, capacity planning, and observability of evictions.

**Pitfalls / follow-up:** Equal expiration times can create a thundering herd, and `volatile-*` policies may do nothing if too few keys have TTLs.

## 5. Jedis vs Lettuce vs Redisson

Jedis is a small imperative Redis client designed around synchronous calls and is straightforward for traditional Spring applications. Lettuce is an asynchronous, reactive, and thread-safe client commonly used through Spring Data Redis because it supports high-concurrency connection patterns and Netty-based I/O. Redisson adds higher-level distributed objects, collections, services, semaphores, and locks on top of Redis primitives. The selection should follow application style and required features: a simple synchronous application may use Jedis or Spring Data Redis, while reactive code or distributed coordination may favor Lettuce or Redisson.

**Mechanism / trade-off:** Lettuce can share connections safely across threads, whereas Redisson's `RLock` is convenient but still needs lease and fencing considerations. All clients add dependencies and operational conventions.

**Depth:** Junior: name basic differences. Middle: choose a client based on reactive versus imperative code. Senior: evaluate lock correctness, connection pooling, retries, and cluster behavior.

**Pitfalls / follow-up:** Do not choose a lock library merely because it has a familiar API; confirm lease semantics and invariants with the database.

## 6. How do RedisTemplate and serialization work?

`RedisTemplate` is Spring's higher-level adapter for issuing Redis commands and converting keys and values between Java types and Redis bytes. Its serializers determine both the wire representation and how easily values can be evolved or debugged across deployments. A text-friendly serializer is useful for JSON values and operational visibility, while a compact binary serializer may save storage but creates format and compatibility risks. Templates should usually receive explicit key and value serializers so cache behavior is not accidentally coupled to JVM defaults or class metadata.

**Mechanism / example:** String keys plus JSON values keep operations easy to inspect, for example `RedisTemplate<String, MyDto>`. Hash operations can map Java fields to Redis Hash fields.

**Depth:** Junior: explain serialization as conversion. Middle: compare JSON and binary trade-offs. Senior: plan schema/version compatibility and protect against unsafe deserialization.

**Pitfalls / follow-up:** Never use a JVM-native serializer for untrusted cache data, and never change a key's serialized format without migration or eviction strategy.

## 7. How does Spring caching use cache annotations and where do pitfalls occur?

`@Cacheable` can return a cached value and invoke the method only on a miss, `@CachePut` always executes and refreshes the cache, and `@CacheEvict` removes one or more entries. These annotations are implemented by Spring AOP proxies, so calls through the proxy receive caching behavior. Calling an annotated method from another method in the same bean bypasses the proxy in ordinary proxy mode, and mutable method results or arguments can undermine consistent cache keys. Cache annotations are also easy to overuse across operations with different consistency and failure requirements.

**Mechanism / trade-off:** `@Cacheable` is convenient for cache-aside reads, but database invalidation must be handled explicitly. `@CachePut` is useful after writes, while `@CacheEvict(allEntries=true)` is a coarse and potentially expensive fallback.

**Depth:** Junior: explain annotation behavior. Middle: diagnose proxy and key issues. Senior: define stampede, consistency, and cache observability policies.

**Pitfalls / follow-up:** Cache exceptions and stale data are application decisions, not guaranteed by the annotation; document both policy and fallback behavior.

## 8. Why are KEYS and production large/hot keys dangerous?

The `KEYS` command scans the entire keyspace in the Redis main thread, so a large result can monopolize command processing and create latency for unrelated clients. `SCAN` provides incremental iteration and is safer for operational discovery, although it may return duplicates or miss changes during iteration. Large values also cost memory and network bandwidth when read or copied, and hot keys concentrate traffic onto one shard or connection path. Production debugging should therefore favor bounded, sampled, and incremental operations.

**Mechanism / trade-off:** `SCAN 0 MATCH app:* COUNT 100` can be repeated across cursor values. Large lists or JSON documents can be split into fields or keys, while hot keys may require replicas, local caches, or request coalescing.

**Depth:** Junior: recommend `SCAN` instead of `KEYS`. Middle: explain blocking and hot-key symptoms. Senior: design shard-aware key distribution and failover behavior.

**Pitfalls / follow-up:** “COUNT” does not cap the exact number returned, and `SCAN` is not an atomic snapshot.

## 9. What caching strategies exist?

Cache-aside is a lazy pattern in which application code reads the cache, loads the database on a miss, and writes the result back. Read-through delegates loading to a cache library or service, while write-through updates the cache and backing store in the write path. Write-behind acknowledges quickly and later persists changes asynchronously, trading lower write latency for loss or ordering complexity. The best strategy depends on read/write ratios, consistency tolerance, failure behavior, and whether cache traffic is authorized to own data lifecycle.

**Mechanism / trade-off:** Cache-aside is the common default because it keeps database code explicit. Write-through improves read consistency but may increase write latency, while write-behind requires durable queueing and retry semantics.

**Depth:** Junior: describe cache-aside. Middle: compare write strategies. Senior: analyze consistency, replay, ordering, and operational recovery.

**Pitfalls / follow-up:** Do not cache a database result indefinitely and then claim the database is fully authoritative without invalidation/version rules.

## 10. How ensure database/cache consistency?

Consistency begins with a clear policy: should reads be strongly current, temporarily stale, or ultimately repaired? A common implementation invalidates or updates the cache after a successful database write, so stale entries are not retained indefinitely. For multi-step and distributed flows, an outbox or change-data stream can publish cache-invalidating events without relying on a network call inside the database transaction. Versions and cache keys containing immutable resource revisions can also prevent an older write or event from overwriting a newer cache state.

**Mechanism / trade-off:** Write-to-database, commit, then invalidate has a window where readers may see old cache data. Event-based repair improves eventual consistency but adds message retention and duplicate handling.

**Depth:** Junior: invalidate after writes. Middle: discuss outbox and stale-read windows. Senior: define consistency levels and reconcile events with database truth.

**Pitfalls / follow-up:** Cache invalidation is not a distributed transaction, and retries can reorder writes unless versioning or idempotency is enforced.

## 11. Stampede, penetration, and avalanche

A cache stampede occurs when many requests miss the same uncached key and concurrently reload it, increasing database load. Cache penetration happens when repeated requests target keys that do not exist, so the cache never yields a useful result unless negative results or validation are handled. An avalanche occurs when many entries expire or become unavailable together, producing correlated misses and load spikes. Each failure mode needs a deliberate mitigation rather than simply adding a longer TTL.

**Mechanism / trade-off:** Single-flight or locking reduces stampede load, bounded negative caching handles known misses, and randomized TTL jitter spreads expiry. Both negative caching and long TTLs can hide newly created resources until invalidated.

**Depth:** Junior: identify the three patterns. Middle: propose one mitigation each. Senior: combine request coalescing, rate limits, fallback capacity, and cache metrics.

**Pitfalls / follow-up:** Locking one global key can become a bottleneck, and caching every null result can amplify malicious unbounded-key enumeration.

## 12. Pipelining vs transactions

Pipelining sends multiple Redis commands together to reduce round-trip network cost, but commands are executed independently and no atomic all-or-nothing boundary is implied. Transactions use `MULTI` and `EXEC` to queue commands and execute the queued sequence without interleaving other commands for that transaction. Pipelining is primarily a throughput optimization, while transactions are primarily an atomicity and consistency primitive. Both can improve performance, but they solve different concerns and should not be confused.

**Mechanism / example:** A pipeline may load one hundred independent keys in one network exchange. `MULTI/EXEC` may decrement inventory and add an audit counter as one command sequence.

**Depth:** Junior: distinguish batching from atomicity. Middle: explain queued command behavior. Senior: discuss cluster transaction slots and failure semantics.

**Pitfalls / follow-up:** Redis transactions do not roll back prior commands after a runtime command error, and pipeline responses must be processed completely.

## 13. MULTI, EXEC, WATCH, Lua

`MULTI` begins queuing commands for `EXEC`, while `WATCH` provides optimistic conflict detection: if a watched key changes before `EXEC`, the transaction is aborted. Lua scripts execute server-side and are atomic from the Redis commander's perspective, making them useful for an operation that must read and write several Redis values. Scripts should remain short and deterministic because a slow script blocks normal command execution. These primitives implement server-side coordination, but application code still must handle retries and external side effects.

**Mechanism / trade-off:** A watch loop retries a compare-and-update operation when the key changes. Lua can reduce round trips but is harder to test and deploy than a sequence of well-modeled commands.

**Depth:** Junior: explain queue and watch. Middle: implement retry logic or a bounded Lua script. Senior: discuss atomicity, cluster key placement, replication, and failure semantics.

**Pitfalls / follow-up:** Do not call external services or wait on network work inside Lua, and do not assume every script failure can be retried without validation.

## 14. Distributed lock and Redisson RLock

A distributed lock is a shared mutual-exclusion primitive used to protect a short critical section across processes. Redisson's `RLock` is reentrant, supports lease renewal in many configurations, and integrates with Redis clients. The lock owner should use a unique token, keep the lease short enough to avoid stale ownership, and always release only when still owner. Redis locks help reduce duplicate work but cannot by themselves create correctness if a process pauses, loses Redis connectivity, or continues an external operation after lease expiry.

**Mechanism / trade-off:** Watchdog renewal can keep a lock alive during normal work, but renewal and fencing are both required for the strongest safety. A database compare-and-set or advisory lock may provide the authoritative invariant.

**Depth:** Junior: explain lock acquisition and release. Middle: discuss lease expiry and renewal. Senior: require fencing tokens for irreversible operations and evaluate split-brain behavior.

**Pitfalls / follow-up:** Never store the lock in Redis as if it were permanent, and never assume `unlock()` is safe without ownership verification.

## 15. Redlock and Kleppmann's criticism

Redlock tries to acquire the same lock on a majority of independent Redis instances and considers the lock acquired only within a time-bounded lease. It improves availability compared with a single instance, but Kleppmann's critique emphasizes that distributed locking cannot be proven safe under arbitrary process pause, clock, and network failure without stronger coordination. In an asynchronous system, a token from an older lock owner can still arrive after a new owner begins unless the protected resource validates a fencing token. Thus Redlock may be useful for efficiency locks, but it is not automatically sufficient for correctness-critical state transitions.

**Mechanism / trade-off:** Independent Redis failures and majority timing affect acquisition. Fencing lets the resource reject stale operations regardless of lock state.

**Depth:** Junior: summarize majority acquisition. Middle: explain lease and process-pause risk. Senior: compare to consensus systems and justify database fencing.

**Pitfalls / follow-up:** Do not use wall-clock duration as proof of lock ownership, and do not call Redlock a consensus algorithm.

## 16. Pub/Sub, Streams, and Kafka

Redis Pub/Sub is ephemeral fan-out: subscribers receive live messages while connected, but a disconnected subscriber does not receive a replayable history. Redis Streams retain records and support consumer groups, offsets, pending-entry handling, and acknowledgements, making them closer to a durable messaging log. Kafka provides partitioned distributed logs, retention, replication, ecosystem tooling, and often stronger operational separation from a cache cluster. The choice depends on durability, replay needs, event volume, operational ownership, and whether Redis is already a reliable enough system of record for messaging.

**Mechanism / trade-off:** Pub/Sub is suitable for transient notifications, Streams for modest Redis-owned work queues or event logs, and Kafka for durable cross-service event infrastructure.

**Depth:** Junior: distinguish live fan-out from replay. Middle: explain consumer groups and acknowledgements. Senior: compare retention, replication, recovery, and operational blast radius.

**Pitfalls / follow-up:** Do not use Redis as a core event broker unless its durability and recovery model meet the business requirements.

## 17. Rate limiting and session/JWT storage

Redis is commonly used for rate limits because atomic counters and short TTLs can enforce windows close to the source of traffic. A fixed-window counter is simple, while a sliding-window or token-bucket implementation better handles edge bursts but may require Lua or sorted sets. Redis can store opaque session identifiers or revocation state, but JWT claims are normally self-contained and should be kept short-lived unless server-side state is intentionally added for logout or revocation. Session data should be encrypted or protected at the application boundary and keyed to random identifiers rather than sensitive values.

**Mechanism / trade-off:** `INCR key EX TTL` provides a primitive fixed-window counter, but distributed clocks and TTL timing still need testing. Lua or a sorted set may implement more precise behavior.

**Depth:** Junior: explain counters and TTL. Middle: compare rate-limit algorithms. Senior: design tenant-specific keys, fail-open/fail-closed policy, and revocation federation.

**Pitfalls / follow-up:** Storing raw passwords or personally identifiable JWTs in Redis without encryption and retention controls is unsafe.

## 18. RDB, AOF, and hybrid persistence

RDB creates point-in-time snapshots and is compact and fast to restore, but it can lose writes made since the latest snapshot. AOF records write operations and can offer more frequent or even every-command durability, with a larger file and more recovery complexity. Hybrid persistence combines an RDB base with an AOF tail to improve restore speed while retaining recent operations. The configuration must match the application's recovery-point objective and its acceptable restart time.

**Mechanism / trade-off:** RDB uses snapshotting with a fork in many deployments, AOF uses append semantics and rewriting, and hybrid mode uses both. `fsync` policy determines how many writes survive an operating-system or host crash.

**Depth:** Junior: compare snapshots and append logs. Middle: explain RDB/AOF trade-offs and restore tests. Senior: set RPO/RTO, storage throughput, rewrite schedule, and replication policy.

**Pitfalls / follow-up:** Redis persistence is not a database backup: test backups, encryption, point-in-time restore, and snapshot consistency.

## 19. Replication and Sentinel

Redis replication copies writes asynchronously from a primary to replicas, allowing read scaling, failover candidates, and recovery copies. Sentinel monitors Redis instances and performs coordinated primary promotion, but applications and clients must learn the new primary address after a failover. Replication is not a synchronous consensus mechanism, so a write acknowledged by the old primary may be lost if it had not reached promoted replicas. The deployment therefore needs replication lag monitoring and an explicit policy for failover impact.

**Mechanism / trade-off:** Replicas reduce read pressure and survive primary loss when promoted, but stale reads and data loss remain possible. Sentinel helps automation, while cluster mode provides partitioned scaling.

**Depth:** Junior: explain primary/replica topology. Middle: discuss async replication and promotion. Senior: evaluate quorum, split-brain, and application retry behavior.

**Pitfalls / follow-up:** Do not read from replicas for authoritative writes or assume replica lag is zero after every failover.

## 20. Cluster: 16384 slots and limitations

Redis Cluster divides the keyspace into 16384 hash slots and assigns ranges of slots to primary nodes. Cluster-aware clients route a command to the node owning a key's slot and follow topology redirects during resharding or failover. Multi-key operations work only when all keys belong to the same slot, commonly enforced with a hash tag, but this can create a hot spot. Cluster mode improves horizontal scaling and slot-based failover, but it also changes operational and application semantics compared with a standalone instance.

**Mechanism / example:** Keys `{cart}:1` and `{cart}:2` share a hash tag and can participate in same-slot operations. Transactions and Lua can span only permitted key combinations.

**Depth:** Junior: explain slots and routing. Middle: describe hash tags and resharding. Senior: analyze hot slots, topology events, and cross-slot limitations.

**Pitfalls / follow-up:** Hash tags avoid multi-key limits but concentrate many keys onto one shard, so capacity analysis is required.

## 21. Ecosystem forks/modules

Redis-compatible forks and modules extend or alter the ecosystem for licensing, performance, persistence, or specialized data needs. Valkey is an open-source fork emphasizing compatible server behavior, while Dragonfly pursues architecture and performance alternatives. Modules can add search, indexing, probabilistic structures, graph, or vector features, but they also add deployment, upgrade, memory, and support considerations. The safest choice is one supported by the team's infrastructure and the application's exact consistency and availability requirements.

**Mechanism / trade-off:** Compatibility does not guarantee identical memory model, command behavior, or operational tooling. Test module behavior and failure modes with representative workloads.

**Depth:** Junior: know that alternatives exist. Middle: compare compatibility and features. Senior: evaluate licensing, support, observability, and migration risk.

**Pitfalls / follow-up:** Do not design around a module feature unless the team can test failover and upgrade behavior in production-like environments.

## 22. Test Redis and diagnose latency

Redis tests should use Testcontainers or a dedicated ephemeral instance for integration behavior, while unit tests mock only the application adapter and verify serialization separately. A load test should cover large values, pipelines, expiration, eviction, cluster routing, and failover rather than only simple `SET`/`GET` throughput. Operational diagnosis begins with slow logs, command latency reports, CPU and memory metrics, network errors, eviction counts, persistence activity, and connection pool saturation. The goal is to correlate latency spikes with commands and resource pressure before changing cache size or algorithms.

**Mechanism / trade-off:** `MONITOR` can demonstrate behavior but is not suitable as a long-running production solution. Use `SLOWLOG`, histograms, and Redis/client metrics instead.

**Depth:** Junior: run a containerized integration test. Middle: inspect slowlog and latency. Senior: diagnose hot keys, persistence, network, CPU, and failover with load profiles.

**Pitfalls / follow-up:** Benchmarking `localhost` does not measure network, cluster redirects, failover, or production payload costs.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
