# JPA and Hibernate

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. What is JPA?

JPA is a specification for object-relational mapping. Hibernate is a common implementation.

## 2. What is the persistence context?

It is the managed set of entities for an entity manager and unit of work. It supports identity map behavior, dirty checking, and automatic flush decisions.

## 3. What is the N+1 problem?

A query loads a collection of roots and then one query per root loads a relation. Fix by join fetch, entity graphs, batch fetching, or projection, depending on the use case.

## 4. What is lazy versus eager loading?

Lazy loading fetches a relation on demand. Eager loading fetches it with the owner. Lazy loading is often safer for query scope but can fail after a transaction closes.

## 5. What are entity states?

New, managed, detached, removed, and perhaps read-only variants describe whether JPA tracks an object and where it belongs to a persistence context.

## 6. What is dirty checking?

The persistence context compares managed entity state with its snapshot and emits updates during flush.

## 7. What is optimistic locking?

A version or timestamp detects concurrent updates and rejects stale writes. It reduces lock duration and can raise conflict exceptions for callers to resolve or retry.

## 8. What is pessimistic locking?

The database locks rows until the transaction completes. It is appropriate for operations that cannot safely merge but can reduce throughput and increase deadlock risk.

## 9. Why can bidirectional relationships cause recursion?

Each side serializes or maps the other indefinitely. Use DTO views, `@JsonManagedReference`/`@JsonBackReference` with care, or Jackson views and inspect the domain model.

**Follow-up:** Which projection would you choose to avoid loading a complex entity graph for a list API?

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
