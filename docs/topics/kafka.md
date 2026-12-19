# Apache Kafka

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. What is a Kafka topic?

A topic is a durable, append-oriented stream of messages partitioned for scale and parallelism.

## 2. What is a partition?

A partition is an ordered log and unit of parallelism and replication. A key normally determines partition placement, preserving ordering for that key.

## 3. What is a consumer group?

A group shares partitions among consumers for parallel processing. Each partition is assigned to one active consumer in a group at a time.

## 4. What happens if there are more consumers than partitions?

Extra consumers remain idle until a rebalance creates additional work or another consumer leaves.

## 5. What are at-most-once and at-least-once delivery?

At-most-once may lose a message but does not redeliver. At-least-once can redeliver and requires consumers to tolerate duplicates.

## 6. What is exactly-once semantics?

EOS combines transactional publishing and read-process-write behavior in supported Kafka integrations. It reduces duplicates but does not make external side effects atomic without an outbox or idempotent consumer.

## 7. What is an offset?

An offset identifies a message position in a partition. Consumers commit offsets after or alongside processing to define recovery position.

## 8. What is rebalancing?

A rebalancing event changes partition ownership among consumers. It can pause work and increase duplicates or latency, so processing and commit strategies must be cooperative and safe.

## 9. What is the outbox pattern?

A database transaction writes a business change and an outbox record. A relay publishes the event, closing the gap between database commit and message delivery.

## 10. How does Kafka retain old messages?

Retention uses time, size, and log-compaction policies depending on topic configuration. Consumers should not depend on Kafka as a permanently queryable database.

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

**Follow-up:** Design a safe Kafka consumer for an order service that may receive duplicate payment events.
