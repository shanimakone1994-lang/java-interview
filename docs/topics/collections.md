# Java Collections

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. How do `List`, `Set`, and `Queue` differ?

A `List` preserves positions and allows duplicates. A `Set` models unique elements. A `Queue` defines processing order and operations for head/tail access.

## 2. When should you choose `ArrayList` over `LinkedList`?

Choose `ArrayList` for indexed access and most iteration or append-heavy workloads. `LinkedList` adds and removes at ends efficiently in some cases but has poor cache locality and more pointer overhead.

## 3. How do `HashSet`, `LinkedHashSet`, and `TreeSet` differ?

- `HashSet`: fast membership, no iteration order guarantee.
- `LinkedHashSet`: insertion-order iteration.
- `TreeSet`: sorted unique elements using natural or custom ordering.

## 4. How does `HashMap` find a bucket?

It hashes the key, derives an index from the capacity, compares keys using `equals()`, and manages collisions in linked bins or trees.

## 5. Why must `equals()` and `hashCode()` be consistent?

Equal keys must share the same hash code. Otherwise a `HashMap` can store an equal object in a bucket that a lookup never searches.

## 6. What is `ConcurrentHashMap` designed for?

It provides thread-safe concurrent reads and writes with finer-grained concurrency than an externally synchronized map. Compound operations can still require an explicit atomic method or lock.

## 7. How do fail-fast, snapshot, and weakly consistent iterators differ?

Fail-fast iterators may best-effort detect structural modification and throw `ConcurrentModificationException`; this is not a thread-safety guarantee. “Fail-safe” is informal terminology. `CopyOnWriteArrayList` uses snapshot iterators, while `ConcurrentHashMap` iterators are weakly consistent and may reflect some concurrent updates.

## 8. How do `Comparable` and `Comparator` differ?

`Comparable` defines an object's natural ordering through `compareTo()`. `Comparator` provides an external ordering strategy and can support multiple sort policies.

## 9. What happens when a collection is modified during iteration?

Use iterator removal or collect changes and apply them after iteration. Collection implementations differ, so relying on unspecified behavior is unsafe.

## 10. How do generics improve collection safety?

They move element-type mismatches from runtime casts to compile-time checks.

```java
List<String> names = new ArrayList<>();
names.add("Ada");
String name = names.get(0);
```

## 11. What is copy-on-write useful for?

`CopyOnWriteArrayList` suits rare writes and frequent reads, because each mutation copies the backing array. It has poor throughput for repeated writes.

## 12. How would you choose a collection for a cache?

Define concurrency, eviction, TTL, ordering, memory, and hit-rate needs. A plain collection is rarely sufficient for production caching; a dedicated cache or Redis may be more appropriate.

## Fast revision notes

- Arrays have fixed length; collections provide resizable, generic containers. `Map` is separate from the `Collection` interface hierarchy.
- `Collections` is the `java.util` utility class; `Collection` is an interface. The Collections Framework includes both plus their implementations and algorithms.
- `PriorityQueue` removes by priority, not insertion order; its iterator is not sorted. `ArrayDeque` supports both ends and is generally preferred over legacy `Stack`.
- `HashMap` uses `equals`/`hashCode`; `IdentityHashMap` uses `==`. `WeakHashMap` can lose entries after keys become otherwise unreachable, with nondeterministic GC timing.
- Fail-fast is best-effort modification detection. `CopyOnWriteArrayList` iterators are snapshots; `ConcurrentHashMap` iterators are weakly consistent. “Fail-safe” is informal terminology.
- Sort with `Comparator.comparing...` or `Integer.compare`, not subtraction; subtraction can overflow.
- `Properties` is useful for non-secret string configuration. Never commit actual credentials or tokens; load sensitive values from environment variables or a secret manager.

For detailed API examples, map/collection comparisons, and sorting guidance, see the [complete Collections guide](../complete/04-collections.md).

## Visual hierarchy

```mermaid
flowchart TD
    C[Collection] --> L[List]
    C --> S[Set]
    C --> Q[Queue]
    M[Map] -. distinct contract .-> C
```

**Follow-up:** Why can a large hash bucket become slow, and how do modern implementations mitigate it?

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
