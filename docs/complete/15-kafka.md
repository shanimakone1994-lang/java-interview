# 15. Kafka

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## Visual overview

![Kafka topic, partition, consumer, and offset architecture](../../assets/diagrams/kafka-architecture.svg)

### Simple mental model

Think of Kafka as a **durable event notebook**:

1. A producer writes an event.
2. A topic stores the event in partitions.
3. A key decides which partition receives the event.
4. A consumer group processes events.
5. An offset remembers how far each partition was processed.

```java
// The same orderId always goes to the same partition.
producer.send(new ProducerRecord<>("orders.created", order.id(), order));

// Commit only after processing and saving the result successfully.
kafkaTemplate.send("orders.created", order.id(), order);
consumer.commitSync();
```

## 1. What is a topic?
A Kafka topic is a named append-oriented stream whose records are grouped for publication and consumption. It is not a queue in which an individual record is removed from the log by one consumer; it retains records according to topic policy and exposes offsets. Topics provide scaling units and logical event categories. Producers publish to them and consumer groups independently maintain reading positions.
**Mechanism / example:** `orders.created` can contain order records partitioned for parallel processing and retention.
**Depth:** Junior: named stream. Middle: partitions and offsets. Senior: retention, replication, and ownership.
**Pitfalls / follow-up:** A topic name is not a schema contract; schema versioning and compatibility are separate.

## 2. What is a partition?
A partition is an ordered append-only sequence of records and one unit of Kafka parallelism. Producers append records, and consumer groups assign at most one active consumer per partition in a group. Partition ordering is guaranteed only within that partition, not across all topic partitions. Replicas and leaders give each partition durability and availability.
**Mechanism / trade-off:** Keyed records target the same partition and preserve key-level order, while unkeyed records distribute by producer policy.
**Depth:** Junior: ordered log. Middle: key and ordering. Senior: partition count and rebalancing.
**Pitfalls / follow-up:** Increasing partition count is not a free latency or ordering solution.

## 3. Data distribution
Kafka maps a keyed record to a partition so records with the same key stay ordered and co-located. Unkeyed records use producer partitioning behavior such as round-robin or sticky batching, while custom partitioners can encode application-specific routing. Key choice therefore affects both load distribution and business ordering. A hot key can send disproportionate traffic to one partition.
**Mechanism / example:** Use `orderId` to keep all events for an order in one partition, but avoid using a constant tenant key for broad distribution.
**Depth:** Junior: keys select partitions. Middle: explain ordering. Senior: handle hot keys and rescaling.
**Pitfalls / follow-up:** Partitioning by mutable or high-cardinality fields can change routing and ordering assumptions.

## 4. Message key
A message key identifies a routing and ordering affinity for the record. Kafka uses it to choose a partition, allowing all records with that key to be consumed in partition order. A key is not guaranteed to be unique and is often a business ID or shard key. Null keys distribute records instead of guaranteeing key affinity.
**Mechanism / trade-off:** `orderId` preserves per-order sequence, while `customerId` preserves per-customer sequence.
**Depth:** Junior: routing. Middle: key ordering. Senior: hot partitions and key evolution.
**Pitfalls / follow-up:** Adding a key with low cardinality can create a skewed partition and bottleneck.

## 5. Consumer Group
A consumer group is a set of consumers that collectively read a topic, splitting partitions among active members. Each partition is assigned to only one member in a group at a time, so work can scale up to the partition count. Separate groups independently maintain offsets and receive the same records. Membership changes trigger reassignment.
**Mechanism / example:** Three consumers and six partitions give each consumer two partitions, subject to assignment strategy.
**Depth:** Junior: shared consumers. Middle: offsets and rebalance. Senior: assignment and cooperative processing.
**Pitfalls / follow-up:** Scaling consumers beyond partitions leaves extra consumers idle.

## 6. Load balancing
Kafka balances partitions among consumer-group members on join, leave, and partition-metadata changes. It assigns work, but application processing speed and partition skew still determine effective load. Rebalances pause or slow consumption and can produce duplicate processing with unsafe offsets. Cooperative strategies and bounded processing reduce disruption.
**Mechanism / trade-off:** Static membership and cooperative assignment can reduce unnecessary movement.
**Depth:** Junior: partition assignment. Middle: rebalance behavior. Senior: lag-aware scaling and stabilization.
**Pitfalls / follow-up:** A slow partition can hold a group even if total CPU appears available.

## 7. More consumers than partitions
When a consumer group has more active consumers than topic partitions, only as many consumers receive partitions as there are partitions. Extra consumers remain idle and do not improve that topic's throughput. Partition count must match desired parallelism and key distribution. Too few partitions can also constrain throughput and recovery.
**Mechanism / example:** One partition cannot be processed concurrently by ten consumers in the same group.
**Depth:** Junior: extra idle. Middle: scale partitions. Senior: rebalance and key skew.
**Pitfalls / follow-up:** Adding partitions changes key-to-partition mapping and can affect ordering and routing.

## 8. New consumer
A new consumer joining a group triggers a rebalance and receives some partitions based on assignment strategy. Existing consumers may stop processing briefly while ownership changes. The offset for each newly assigned partition determines where processing resumes. Heartbeats and session configuration control whether a slow consumer appears to have left.
**Mechanism / trade-off:** Cooperative rebalancing moves only a subset of partitions and reduces pause.
**Depth:** Junior: rebalance. Middle: offsets and assignment. Senior: static membership and liveness tuning.
**Pitfalls / follow-up:** Processing is not guaranteed to stop safely unless offset commit and listener logic are coordinated.

## 9. Delivery guarantees
Kafka supports at-most-once, at-least-once, and transactional exactly-once behavior depending on producer, broker, consumer, and external side-effect design. At-most-once may lose data; at-least-once may duplicate; exactly-once protects Kafka read-process-write transactions but not unrelated external writes unless they are idempotent or coordinated. The guarantee is defined per supported flow. Applications must state which part of the pipeline is protected.
**Mechanism / trade-off:** Idempotence prevents producer retries, while transactions coordinate offsets and writes.
**Depth:** Junior: three modes. Middle: producer/consumer settings. Senior: external side-effect boundaries.
**Pitfalls / follow-up:** Exactly-once Kafka semantics do not make an HTTP call or database update atomic.

## 10. Guarantee differences
At-most-once commits offsets before processing and can lose records if the process crashes after commit. At-least-once commits after processing and can redeliver if processing completes without a commit. Exactly-once uses transactional producer and consumer patterns to coordinate Kafka writes and offsets. It reduces duplicates within Kafka but still requires application safeguards.
**Mechanism / example:** Process then manual-commit is at-least-once; transaction plus read-process-write is exactly-once for Kafka state.
**Depth:** Junior: loss versus duplicate. Middle: commit timing. Senior: EOS scope.
**Pitfalls / follow-up:** “Exactly once” can be misused for external business operations.

## 11. Exactly-once configuration
Exactly-once requires an idempotent transactional producer and, for read-process-write consumers, transaction-aware Kafka integration. The application uses a transactional ID and reads and writes within a defined consume-transform-produce flow. Offsets are committed as part of the transaction, preventing the Kafka side of the pipeline from observing duplicates after recovery. External databases or APIs still need idempotency keys or outbox patterns.
**Mechanism / trade-off:** Enable transactions only with compatible brokers and clients, and keep transaction duration short.
**Depth:** Junior: EOS settings. Middle: Kafka Streams or Spring Kafka. Senior: external atomicity.
**Pitfalls / follow-up:** Transactional IDs and group IDs must be managed so restarts do not block old fencing state.

## 12. Offset
An offset identifies a record's position in a partition and is not a global topic position. Consumers use offsets to resume, replay, or seek work. Committed offsets represent how much a consumer group has acknowledged, and latest/earliest times refer to available log positions. Offset handling is central to delivery semantics.
**Mechanism / example:** Resetting a consumer to offset 1000 starts with the next record at that position, subject to retention.
**Depth:** Junior: position in partition. Middle: commit and seek. Senior: recovery and replay design.
**Pitfalls / follow-up:** An offset that has been deleted by retention cannot be replayed.

## 13. Commit offset
An offset is committed after or alongside processing to represent the last position that should not be replayed. Manual commit gives the application control, and commit timing can be coordinated with database writes or Kafka transactions. Committing too early risks loss, while committing too late can redeliver duplicates. It should match the application's processing boundary.
**Mechanism / trade-off:** Commit after database side-effect success for at-least-once; use transaction for read-process-write EOS.
**Depth:** Junior: commit progress. Middle: manual semantics. Senior: fence external effects.
**Pitfalls / follow-up:** Auto commit can run while work is still being processed or while a batch is retrying.

## 14. Auto vs manual commit
Auto commit is simple and periodically records the consumer position, but it may commit records that failed or were never processed by application logic. Manual commit allows a service to commit only after durable processing or transaction success. Manual commits add complexity and must handle rebalances and duplicates. Most interview answers choose manual for business-critical side effects.
**Mechanism / trade-off:** Batch auto-commit is convenient for low-value telemetry, while database/idempotency flows need manual commits.
**Depth:** Junior: auto simpler. Middle: manual control. Senior: transaction and rebalances.
**Pitfalls / follow-up:** Manual commit alone does not prevent duplicate processing from crashes or external writes.

## 15. Rebalancing
Rebalancing occurs when consumer group membership or partition metadata changes and ownership is reassigned. It can stop consumption temporarily and may invalidate in-progress work. Application listeners should complete or release resources safely during revoke. Cooperative assignment reduces movement of unaffected partitions.
**Mechanism / example:** A pod scaling event triggers new assignment and commits before partitions move.
**Depth:** Junior: assignment change. Middle: revoke/assign. Senior: static/cooperative rebalance.
**Pitfalls / follow-up:** Long processing tasks or missed heartbeats can make rebalances more frequent.

## 16. Replication
Kafka replication stores each partition on a set of brokers, with one leader and multiple followers. Followers copy records and remain candidates for leadership. Replication improves durability and availability but not delivery semantics when too few replicas acknowledge. Topic and broker settings control the factor and allowed in-sync replicas.
**Mechanism / trade-off:** More replicas improve fault tolerance but consume disk and network capacity.
**Depth:** Junior: copy partition. Middle: leader/follower. Senior: rack awareness and failover.
**Pitfalls / follow-up:** Replication is asynchronous or acknowledged according to producer settings and in-sync state.

## 17. Leaders and followers
The partition leader accepts writes and serves reads by default, while followers replicate its log. If the leader fails, an eligible in-sync replica is elected. Producer acknowledgments determine whether a write waits for leader or ISR durability. Leadership can move independently for different partitions.
**Mechanism / example:** `acks=all` waits for acknowledgments from the in-sync replica set.
**Depth:** Junior: leader handles I/O. Middle: follower election. Senior: ISR and rack strategy.
**Pitfalls / follow-up:** An ISR with one replica can make a single broker loss equivalent to data loss or unavailability.

## 18. ISR
The in-sync replica set contains partition replicas that are close enough to the leader to participate in acknowledgments and election. It shrinks when a follower falls behind or becomes unavailable. `acks=all` depends on ISR rather than every configured replica. ISR changes are observable and affect durability decisions.
**Mechanism / trade-off:** Larger replication factor plus sufficient ISR improves tolerance to failures.
**Depth:** Junior: caught-up replicas. Middle: acks and ISR. Senior: min ISR and disk lag.
**Pitfalls / follow-up:** Replication factor alone does not guarantee a healthy ISR.

## 19. Fault tolerance
Kafka fault tolerance combines replication, ISR, leader election, acknowledgments, and retained logs. Producer settings determine write durability, and consumer commit/rebalance handling determines recovery. A broker loss may be tolerated if every partition has an eligible replica. Tolerance should be tested across broker, rack, and network failures.
**Mechanism / trade-off:** Replicate across racks and wait for ISR, while keeping topic capacity within failover limits.
**Depth:** Junior: replicas and leader. Middle: configure ack and ISR. Senior: disaster recovery and quorum.
**Pitfalls / follow-up:** Kafka cannot guarantee no loss if application data is accepted with weak acknowledgments and no redundancy.

## 20. Producer acks
`acks=0` sends without broker acknowledgment, `acks=1` waits for leader acknowledgment, and `acks=all` waits for in-sync replica acknowledgment. Stronger acknowledgments improve durability but add latency and require enough ISR replicas. Idempotence and transactions build on acknowledgment semantics. The exact choice depends on loss tolerance.
**Mechanism / trade-off:** Financial events often use `acks=all` plus retries and idempotent IDs.
**Depth:** Junior: 0/1/all. Middle: durability versus latency. Senior: ISR and broker failure modes.
**Pitfalls / follow-up:** Ack settings do not prevent application duplicates if retries occur.

## 21. Producer batch
A producer batch combines records for fewer network requests and more efficient compression. Batch size and linger time trade latency against throughput. Oversized records or unequal keys can change partition and memory behavior. Batching is usually transparent to consumers.
**Mechanism / example:** `linger.ms` waits briefly to fill a batch; `batch.size` limits the buffer allocated per partition.
**Depth:** Junior: throughput. Middle: tune batch/linger. Senior: memory and tail latency.
**Pitfalls / follow-up:** Batching too aggressively can increase p95 latency and memory retention.

## 22. Compression
Compression reduces network and broker storage cost by encoding similar data into smaller batches. CPU and latency increase depending on algorithm and payload. It is most effective on repetitive JSON or text, while already compressed binary data may see little gain. Compression is configured by producer and interpreted transparently by consumers.
**Mechanism / trade-off:** Snappy/lz4 favor speed; gzip/zstd can reduce bytes further at more CPU cost.
**Depth:** Junior: reduce bandwidth. Middle: compare algorithms. Senior: test broker CPU and end-to-end latency.
**Pitfalls / follow-up:** Compression alone does not fix oversized records or a schema that repeats full objects.

## 23. Idempotent producer
An idempotent producer adds producer sequence metadata so broker retries do not create duplicate records in the same partition sequence. It is a producer-session guarantee and may be enabled for a stronger delivery path. It does not make external database writes or cross-topic publishing atomic. Transactional producers can coordinate several writes and offsets.
**Mechanism / trade-off:** A retried send with the same sequence is recognized as duplicate by the broker.
**Depth:** Junior: prevent retry duplication. Middle: combine with acks. Senior: EOS and fencing.
**Pitfalls / follow-up:** Idempotence is scoped to the producer session and partition sequence, not all application duplicates.

## 24. Reading errors
Consumer code should separate transient broker/network failures, retryable processing exceptions, deserialization errors, and permanent validation failures. Transient failures can retry or pause, while poison records need DLQ or quarantine handling. Delayed retries may need backoff and dedicated topics. Metrics and correlation IDs should identify the record and error.
**Mechanism / trade-off:** Retry and DLQ topics preserve the original payload and event identity.
**Depth:** Junior: catch and retry. Middle: classify errors. Senior: replay and poison-pill policy.
**Pitfalls / follow-up:** Blind infinite retry blocks partition progress and loses visibility.

## 25. DLQ
A dead-letter topic stores records that cannot be processed safely after retries or due to permanent validation. It should include original headers, error metadata, and attempts without exposing secrets. Operators can inspect, repair, and replay messages under controlled conditions. A DLQ does not make broken data disappear or eliminate root-cause work.
**Mechanism / example:** Publish a failed payment event with error code and original event ID to `payments.dlq`.
**Depth:** Junior: store bad records. Middle: metadata and retry. Senior: replay governance.
**Pitfalls / follow-up:** Unbounded DLQs need retention and monitoring just like main topics.

## 26. Consumer lag
Consumer lag is the difference between the latest partition offset and the consumer group's committed or processed position. It indicates backlog, not necessarily total application delay if records are old or partitions uneven. Lag should be monitored per topic and partition and compared with throughput and processing deadlines. Sudden lag growth is often a capacity or poison-record problem.
**Mechanism / trade-off:** Add consumers only until partition count and key skew permit parallelism.
**Depth:** Junior: backlog offset. Middle: per-partition metrics. Senior: lag SLO and scaling.
**Pitfalls / follow-up:** Empty groups, new group offsets, and compacted topics can make lag metrics misleading.

## 27. Retention
Retention controls how long or how much log data Kafka keeps, by time, size, or compaction policy. It defines replay capacity and storage cost. When retention expires, a consumer cannot recover an old offset unless data exists elsewhere. Archival and replay requirements should be documented outside the broker.
**Mechanism / example:** Time retention keeps seven days of audit events, while compaction retains the latest value for each key.
**Depth:** Junior: time/size. Middle: compaction. Senior: disaster recovery and archive.
**Pitfalls / follow-up:** Kafka is not guaranteed to be a complete durable database for every business record.

## 28. Deletion
Kafka deletes old log segments after retention criteria are met or applies compaction for topics using key-based cleanup. Deletion is append-log lifecycle, not immediate removal of all copies when a record is consumed. Compaction removes older values for keys but retains tombstone records until cleanup. Data governance should account for both broker storage and downstream copies.
**Mechanism / trade-off:** Time retention is suitable for event history; compacted topics suit latest-state tables.
**Depth:** Junior: old segments disappear. Middle: tombstones. Senior: privacy and audit lifecycle.
**Pitfalls / follow-up:** Compaction may not remove all historical copies immediately and cannot replace deletion at downstream consumers.

## 29. Read specific partition
A direct consumer can assign a partition and seek to a known offset or timestamp. This bypasses normal group assignment but can be useful for replay, diagnostics, or one-off processing. The application must track and commit offsets deliberately. Partition leaders and retention still determine whether data exists.
**Mechanism / example:** Assign partition 2 and seek to `endOffset - 100` for recent records.
**Depth:** Junior: assign and seek. Middle: timestamp/offset. Senior: replay isolation.
**Pitfalls / follow-up:** Direct assignment does not participate in group balancing and should not replace normal consumption casually.

## 30. Consumer filtering
Filtering should occur only after deciding whether a record belongs to the consumer contract. A consumer may skip records by key or payload, but skipping does not reduce broker traffic or automatically offset stale state. Kafka Streams or broker-side topic filters can reduce processing complexity. The application should also commit offsets past discarded records.
**Mechanism / trade-off:** Filter by stable headers or a partition-aware key when possible; deserializing every payload is the fallback.
**Depth:** Junior: skip record. Middle: filter in Streams. Senior: partition routing and schema design.
**Pitfalls / follow-up:** Skipping records while failing to commit or track audit data can create silent loss.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
