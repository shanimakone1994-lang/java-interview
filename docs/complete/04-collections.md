# 04. Collections

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. Collection interfaces
The Java Collections Framework defines `Collection`, `List`, `Set`, `Queue`, `Deque`, `Map`, and supporting implementations. `Collection` exposes size and iteration operations, but `Map` is a separate key/value hierarchy. Interfaces describe contracts and implementations differ in order, uniqueness, thread safety, and performance. Choosing the interface helps code depend on behavior rather than storage details.
**Mechanism / trade-off:** Program to `List`, `Set`, or `Map` unless mutation or ordering requires a concrete contract.
**Depth:** Junior: hierarchy. Middle: interfaces. Senior: abstraction.
**Pitfalls / follow-up:** `Map` is not a subtype of `Collection`.

## 2. List, Set, Queue
A `List` preserves position and permits duplicates, a `Set` models uniqueness and may or may not preserve order, and a `Queue` adds head/tail processing semantics. They are useful for different access patterns. A `Deque` supports both ends. Choosing the right contract prevents misuse of collection APIs.
**Mechanism / example:** List for display order, Set for membership, Queue for FIFO processing.
**Depth:** Junior: differences. Middle: implementations. Senior: concurrency.
**Pitfalls / follow-up:** Set uniqueness depends on equals/hashCode or comparator consistency.

## 3. ArrayList vs LinkedList
`ArrayList` uses a resizable array and provides fast indexed access and iteration. `LinkedList` uses nodes and is efficient for end operations but slower for indexed lookup and cache traversal. Modern workloads usually favor ArrayList because it has better locality and lower per-element overhead. LinkedList is useful for a Deque-like role or known-node insertion.
**Mechanism / trade-off:** Contiguous backing storage versus pointer nodes.
**Depth:** Junior: array versus nodes. Middle: complexity. Senior: cache behavior.
**Pitfalls / follow-up:** LinkedList is rarely faster for ordinary middle iteration or random access.

## 4. Choose ArrayList vs LinkedList
Choose ArrayList for indexing, iteration, append-heavy work, and cache efficiency. Choose LinkedList or, preferably, ArrayDeque for deque behavior and known-node operations where pointer structure matters. LinkedList adds memory overhead and poor locality. Benchmarks should guide unusual workloads.
**Mechanism / example:** Use ArrayList for search results and ArrayDeque for a stack or queue.
**Depth:** Junior: choice. Middle: complexity. Senior: workload.
**Pitfalls / follow-up:** LinkedList does not make insertion at an index O(1) unless the node is already known.

## 5. ArrayList complexity
ArrayList get/set and append are normally O(1), insert/remove in the middle are O(n), and resizing is amortized O(1) for append. Iteration is efficient due to contiguous memory. Capacity grows can create temporary allocation and copying. Pre-sizing reduces growth overhead.
**Mechanism / trade-off:** Pre-sizing known large lists avoids reallocation.
**Depth:** Junior: complexity. Middle: amortized. Senior: GC.
**Pitfalls / follow-up:** Append capacity does not guarantee no GC; element copies still have cost.

## 6. LinkedList complexity
LinkedList lookup and index access are O(n) because traversal begins at a head or tail. Add/remove with a known node can be O(1), while add by index is O(n). It is useful for a Deque but has high object allocation and poor cache locality. Iteration is better than indexed traversal.
**Mechanism / trade-off:** Node pointer updates versus array shifting.
**Depth:** Junior: O(n) lookup. Middle: iterator removal. Senior: memory.
**Pitfalls / follow-up:** LinkedList iterator removal is not automatically faster in every JVM benchmark.

## 7. Vector
Vector is a legacy synchronized dynamic array. Every method is synchronized and it grows with an old implementation model. Modern code normally uses ArrayList for one-threaded or externally locked work and copy-on-write or concurrent structures for concurrency. Its synchronization is coarse and can add overhead.
**Mechanism / trade-off:** Legacy thread safety versus modern fine-grained choices.
**Depth:** Junior: synchronized. Middle: replace. Senior: migration.
**Pitfalls / follow-up:** Synchronizing Vector methods does not make compound operations atomic.

## 8. Stack
Stack is a legacy LIFO type with synchronized methods. New code should use `Deque` implementations such as `ArrayDeque`. Deque offers `push`, `pop`, and `peek` without the legacy API. ArrayDeque is efficient and has no synchronization.
**Mechanism / example:** `Deque<Integer> stack = new ArrayDeque<>();`.
**Depth:** Junior: use Deque. Middle: LIFO. Senior: concurrency.
**Pitfalls / follow-up:** `Stack` is legacy and can be replaced without changing behavior.

## 9. Queue implementations
ArrayDeque is an efficient bounded or growable FIFO/deque, LinkedList implements List and Deque, PriorityQueue orders elements instead of insertion, and concurrent queues support thread-safe handoff. Blocking queues add capacity and producer/consumer semantics. Choose based on ordering and thread safety.
**Mechanism / trade-off:** FIFO, priority, and blocking queues solve different producer needs.
**Depth:** Junior: implementations. Middle: choose. Senior: backpressure.
**Pitfalls / follow-up:** PriorityQueue iteration is not globally sorted.

## 10. Deque
A Deque supports insertion, removal, and inspection at both head and tail. It can serve as a stack or queue and is preferred over legacy Stack. Implementations include ArrayDeque and LinkedBlockingDeque. It has clear first/last semantics.
**Mechanism / example:** `push`/`pop` for stack, `offer`/`poll` for queue.
**Depth:** Junior: double-ended. Middle: API. Senior: concurrent queue.
**Pitfalls / follow-up:** ArrayDeque rejects null elements in the standard implementation.

## 11. HashSet/LinkedHashSet/TreeSet
HashSet provides unique membership with no order guarantee, LinkedHashSet preserves insertion order, and TreeSet maintains sorted unique elements. HashSet and LinkedHashSet use hash/equals; TreeSet uses natural or comparator order. The choice depends on iteration and lookup needs.
**Mechanism / trade-off:** Hash for speed, linked for insertion order, tree for sorted ranges.
**Depth:** Junior: three types. Middle: complexity. Senior: key invariants.
**Pitfalls / follow-up:** Mutable set elements can break hash or comparator contracts.

## 12. HashSet internals
HashSet delegates storage to a backing HashMap. Elements become keys and a shared placeholder becomes value. Lookup depends on equals/hashCode. It is therefore fast on average and sensitive to key contract quality.
**Mechanism / example:** `HashSet.add(x)` calls map key insertion.
**Depth:** Junior: backed map. Middle: equals. Senior: collisions.
**Pitfalls / follow-up:** HashSet permits at most one null element.

## 13. TreeSet
TreeSet is a NavigableSet backed by a red-black tree. It maintains natural or comparator order and supports range and ceiling/floor operations. Add/remove/get are O(log n). Elements must be mutually comparable.
**Mechanism / trade-off:** Sorted operations versus hash lookup.
**Depth:** Junior: sorted. Middle: comparator. Senior: ranges.
**Pitfalls / follow-up:** A comparator inconsistent with equals can cause surprising membership.

## 14. Map implementations
Map implementations include HashMap, LinkedHashMap, TreeMap, WeakHashMap, Hashtable, ConcurrentHashMap, and EnumMap. Each differs in order, concurrency, null support, memory, and key restrictions. Choose by access pattern and key identity. Map is not a Collection subtype.
**Mechanism / trade-off:** Hash, linked, tree, weak, concurrent, or enum storage.
**Depth:** Junior: list. Middle: choose. Senior: specialized maps.
**Pitfalls / follow-up:** Iteration order differs and should not be assumed.

## 15. HashMap/LinkedHashMap/TreeMap
HashMap has fast lookup and no guaranteed iteration order, LinkedHashMap preserves insertion or access order, and TreeMap maintains sorted keys. LinkedHashMap is useful for LRU-like structures, while TreeMap supports ranges and navigation. HashMap mutability and key contracts still apply.
**Mechanism / trade-off:** Lookup, insertion order, or sorted order.
**Depth:** Junior: compare. Middle: complexity. Senior: cache.
**Pitfalls / follow-up:** LinkedHashMap access-order can mutate iteration as entries are read.

## 16. When TreeMap
Use TreeMap when keys must be sorted or range queries are needed. It supports subMap, headMap, tailMap, ceiling, floor, and navigation operations. It is O(log n) for lookup and update. It is not as fast or memory-light as HashMap for simple lookup.
**Mechanism / example:** Select transactions between two timestamps.
**Depth:** Junior: sorted. Middle: navigable. Senior: range and concurrency.
**Pitfalls / follow-up:** Comparator consistency and key mutability are critical.

## 17. WeakHashMap
WeakHashMap uses weak references for keys so entries can be cleared after keys are GC-only unreachable. It can implement caches tied to external key lifetimes. It is not thread-safe and has weak reachability semantics. It is not a replacement for bounded LRU caching.
**Mechanism / trade-off:** GC-controlled eviction versus explicit cache policies.
**Depth:** Junior: weak key. Middle: cache. Senior: reachability.
**Pitfalls / follow-up:** Values may indirectly retain keys through referents and prevent eviction.

## 18. ConcurrentHashMap
ConcurrentHashMap provides thread-safe concurrent reads and writes with internal locking or atomic bin operations. It disallows null keys and values. Individual compound methods such as `compute`, `merge`, and `putIfAbsent` are atomic. Iterators are weakly consistent.
**Mechanism / trade-off:** Fine-grained concurrency improves throughput; full compound transactions still need domain design.
**Depth:** Junior: thread-safe. Middle: atomic methods. Senior: weak consistency.
**Pitfalls / follow-up:** Iteration may not reflect a single instant.

## 19. Thread safety internals
ConcurrentHashMap partitions writes and uses synchronization or CAS on individual bins. Reads may observe lock-free state and can be weakly consistent. Operations are safe for concurrent access but maps do not provide atomic snapshots across keys. Compound domain invariants require an explicit lock or algorithm.
**Mechanism / example:** `computeIfAbsent` atomically computes and inserts per key.
**Depth:** Junior: safe. Middle: atomic. Senior: memory model.
**Pitfalls / follow-up:** Synchronizing on the map externally does not add cross-key atomicity.

## 20. CopyOnWriteArrayList
CopyOnWriteArrayList replaces its backing array on every mutation, providing snapshot iteration for concurrent readers. It is ideal for rare writes and frequent reads, such as listener lists. It is poor for frequent writes and memory-sensitive append-heavy workloads. Iterators reflect a stable snapshot.
**Mechanism / trade-off:** Read concurrency versus copy cost.
**Depth:** Junior: snapshot. Middle: rare writes. Senior: memory.
**Pitfalls / follow-up:** Iterators cannot observe later additions or removals.

## 21. Synchronized collections
Synchronized wrappers protect individual collection calls from concurrent access. Compound operations such as iterate, check, and mutate require external synchronization. `Collections.synchronizedList/Set/Map` are simple legacy choices. Concurrent specialized collections often perform better.
**Mechanism / trade-off:** One lock versus collection-specific concurrency.
**Depth:** Junior: wrapper. Middle: compound. Senior: deadlock.
**Pitfalls / follow-up:** A synchronized iterator can be unsafely used outside a lock.

## 22. Synchronized collection
Wrap a collection with `Collections.synchronizedList`, and synchronize iteration externally if structural changes may occur. Map and Set equivalents exist. The wrapper makes method calls synchronized but not all application operations atomic. Prefer Concurrent collections for high-read concurrency.
**Mechanism / example:** `synchronized(list) { for (x : list) ... }`.
**Depth:** Junior: wrapper. Middle: iteration. Senior: alternatives.
**Pitfalls / follow-up:** External lock must use the wrapper object, not an underlying collection.

## 23. unmodifiableList
`Collections.unmodifiableList` blocks writes through that wrapper but can reflect changes in the underlying source. It is not a deep copy or snapshot. `List.copyOf` is stronger when a snapshot is needed. Unmodifiable methods still allow nested mutable elements.
**Mechanism / trade-off:** View versus copy.
**Depth:** Junior: read-only. Middle: backing. Senior: deep immutability.
**Pitfalls / follow-up:** An unmodifiable wrapper is not thread-safe for concurrent backing mutation.

## 24. Iterator vs ListIterator
Iterator traverses any Collection and supports remove. ListIterator is list-specific and supports bidirectional traversal and element/index operations. Both detect fail-fast structural changes in many implementations. Use iterator remove for a collection-safe removal.
**Mechanism / example:** `it.remove()` removes the last iterated element.
**Depth:** Junior: capabilities. Middle: removal. Senior: fail-safe.
**Pitfalls / follow-up:** Collection `remove` during iteration is unsafe in fail-fast iterators.

## 25. Fail-fast vs fail-safe
Fail-fast iterators detect structural modification and throw `ConcurrentModificationException`. Fail-safe or snapshot iterators avoid that exception but may not reflect live data. Concurrent collection iterators are weakly consistent. The choice determines whether stale or failing iteration is preferable.
**Mechanism / trade-off:** Detection versus stable snapshot.
**Depth:** Junior: exceptions. Middle: weak consistency. Senior: algorithms.
**Pitfalls / follow-up:** Fail-fast is a detection mechanism, not a concurrency guarantee.

## 26. ConcurrentModificationException
This exception occurs when fail-fast iteration detects that a collection changed structurally outside the iterator. It can happen in one thread or across threads. Use iterator remove or collect updates and apply them after iteration. It should not be caught to silently continue in production.
**Mechanism / example:** `for (x : list) list.remove(x)` triggers it.
**Depth:** Junior: remove. Middle: iterator. Senior: concurrent.
**Pitfalls / follow-up:** Concurrent collection updates may not throw it but still yield weak snapshot behavior.

## 27. Remove during iteration
Use the iterator's `remove` method to remove the current element safely in a fail-fast collection. Alternatively, collect removals and apply them after the loop. Concurrent collections may support atomic remove operations, but iteration semantics remain implementation-specific. Never modify a collection directly through enhanced for-loops.
**Mechanism / trade-off:** Iterator remove versus deferred batch.
**Depth:** Junior: iterator. Middle: batch. Senior: concurrency.
**Pitfalls / follow-up:** Removing with `removeIf` is safer for predicates in a single-threaded collection.

## 28. Comparable and Comparator
Comparable is implemented by an object through `compareTo`, defining its natural order. Comparator is a separate strategy implementing comparison for one or multiple sort policies. A class may implement Comparable while callers use Comparator to override ordering. Sorting and ordered collections rely on them.
**Mechanism / example:** String implements Comparable, and a Comparator can sort User by name.
**Depth:** Junior: natural. Middle: external. Senior: consistency.
**Pitfalls / follow-up:** Comparator inconsistent with equals can make ordered sets surprising.

## 29. Difference Comparable vs Comparator
Comparable belongs to the element and usually supplies a canonical order. Comparator belongs to the sorting context and can provide language, direction, or domain-specific order. Comparator can sort classes that do not implement Comparable. Both must satisfy total/partial ordering contracts carefully.
**Mechanism / trade-off:** Natural order versus multiple external strategies.
**Depth:** Junior: interface. Middle: sorted collections. Senior: consistency.
**Pitfalls / follow-up:** A comparator should be transitive and not return inconsistent values for equal objects.

## 30. Collection operations
Collections support add/remove, contains, iteration, bulk operations, size, and view creation through interfaces or utility classes. The exact behavior depends on implementation, especially mutability and thread safety. Streams and sort utilities provide functional-style operations. Production code should validate null, equality, and mutation semantics.
**Mechanism / trade-off:** Interface operations versus implementation-specific methods.
**Depth:** Junior: common API. Middle: bulk. Senior: performance.
**Pitfalls / follow-up:** `addAll` and `removeAll` may behave unexpectedly with null or mutable elements.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
