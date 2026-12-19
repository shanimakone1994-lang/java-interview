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
**Depth:** Junior: capabilities. Middle: removal. Senior: concurrency semantics.
**Pitfalls / follow-up:** Collection `remove` during iteration is unsafe in fail-fast iterators.

## 25. Fail-fast, snapshot, and weakly consistent iterators
Fail-fast is a best-effort attempt to detect structural modification and may throw `ConcurrentModificationException`; it is not a concurrency guarantee. “Fail-safe” is informal terminology, not a standard Java category. `CopyOnWriteArrayList` iterators are snapshot-based, while `ConcurrentHashMap` iterators are weakly consistent and may reflect some concurrent updates without representing one atomic snapshot.
**Mechanism / trade-off:** Best-effort detection versus snapshot or weakly consistent traversal.
**Depth:** Junior: exceptions. Middle: weak consistency. Senior: algorithms.
**Pitfalls / follow-up:** Fail-fast is a detection mechanism, not a concurrency guarantee; choose concurrent iteration semantics deliberately.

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

## Expanded collection reference

### Why the Collections Framework exists

An array has a fixed length and can store one declared element type. An `Object[]` can hold different reference types, but still has fixed length and gives up much of compile-time type safety. The Collections Framework provides resizable, reusable data structures and common interfaces for adding, removing, searching, sorting, and traversing values. Prefer generics such as `List<Student>` over raw collections or `List<Object>` when the element type is known.

The framework's core hierarchy is `Iterable` → `Collection` → `List`, `Set`, and `Queue`; `Deque` extends `Queue`. `Map` is a separate hierarchy because it stores key/value entries rather than individual elements. `Collection` is an interface, `Collections` is the `java.util` utility class with static algorithms and wrappers, and the Collections Framework is the broader set of interfaces, implementations, and algorithms.

### List operations and traversal

Common `List` operations include `add`, indexed `add`, `addAll`, `get`, `set`, `remove`, `contains`, `clear`, `isEmpty`, `size`, `indexOf`, `lastIndexOf`, and `retainAll`. `retainAll(other)` keeps only elements also found in `other`. Index operations can throw `IndexOutOfBoundsException`; `indexOf` returns `-1` when absent. Lists allow duplicates and preserve positional order; null support depends on the implementation.

Use an indexed loop when indexes are needed, an enhanced `for` loop for ordinary read-only traversal, and `Iterator` when removing the current element during traversal. `ListIterator` is list-only and can move forward and backward, report indexes, and replace or add elements. `forEach` is convenient for actions, but should not be used to structurally modify the same collection from inside its callback.

```java
List<String> names = new ArrayList<>(Arrays.asList("Ada", "Lin", "Ada"));
names.retainAll(Collections.singleton("Ada")); // [Ada, Ada]

for (ListIterator<String> it = names.listIterator(names.size()); it.hasPrevious();) {
	System.out.println(it.previous());
}
```

`ArrayList` is a resizable array: indexed access is constant-time, while inserting or removing near the front or middle shifts later elements. It has no-argument, initial-capacity, and collection-copy constructors; supply a reasonable initial capacity when the expected size is known. The default logical capacity is commonly described as 10, though current implementations can defer allocating the backing array until the first insertion. `LinkedList` is a doubly linked list: it avoids shifting once a node/iterator position is reached, but finding an index still takes linear time and each node adds memory overhead. Thus, “LinkedList is faster for insertion” is incomplete; the position must already be known, and actual workloads should be measured.

### Legacy list types and cursors

`Vector` is a legacy synchronized resizable array. Its individual methods synchronize, but a sequence of calls is not automatically atomic. `Stack` extends `Vector` and models LIFO with `push`, `peek`, and `pop`; prefer `Deque` (commonly `ArrayDeque`) for new stack code. `Enumeration` is a legacy forward-only cursor associated with types such as `Vector` and `Hashtable`; use `Iterator` for modern collection traversal. `Iterator` is forward-only and broadly supported; `ListIterator` adds bidirectional list traversal.

### Set behavior and sorted collections

`HashSet` stores unique elements using hashing, does not promise iteration order, and permits one null element. It is backed by a `HashMap`; the default load factor is 0.75, and the default initial capacity is 16 (allocation may be deferred until insertion). `LinkedHashSet` preserves insertion order while providing hash-based membership. Both rely on stable `equals`/`hashCode` implementations while an element is stored.

`TreeSet` is a `NavigableSet` backed by a balanced search tree (a red-black tree in standard implementations), not a general-purpose binary tree. It orders values by natural ordering or a supplied `Comparator` and supports navigation and range operations such as `lower`, `floor`, `ceiling`, `higher`, `headSet`, and `subSet`. Elements must be mutually comparable under the selected ordering. Natural-order `TreeSet` does not accept null; a custom comparator can support null only if it explicitly defines how null compares. A comparator that equates distinct values can cause one to be treated as a duplicate.

### Queue and deque details

The `Queue` API includes exception-throwing and non-throwing pairs: `add`/`offer`, `remove`/`poll`, and `element`/`peek`. The non-throwing forms report failure with `false` or `null` when the operation cannot be completed or the queue is empty. A FIFO queue processes the head first, but not every `Queue` implementation is FIFO.

`PriorityQueue` exposes the least element according to its natural order or comparator at the head; it is not ordered by insertion and its iterator does not promise sorted traversal. Repeatedly call `poll()` to retrieve elements in priority order. `ArrayDeque` supports efficient operations at both ends and is a common non-blocking queue/stack choice; it rejects null elements. Blocking queues are intended for producer/consumer coordination and can provide bounded capacity and backpressure.

### Map operations and implementation choices

One map entry is a key/value pair. Keys are unique according to the map's key-comparison rule; putting an equivalent key replaces its value. Values may repeat. Core methods include `put`, `get`, `remove`, `containsKey`, `keySet`, `values`, `entrySet`, `clear`, `isEmpty`, and `size`. Prefer iterating `entrySet()` when both keys and values are needed, rather than looking up each value again by key. `get` returning null is ambiguous if null values are permitted; `containsKey` distinguishes absent keys from keys mapped to null.

| Implementation | Ordering / comparison | Typical use and caveat |
| --- | --- | --- |
| `HashMap` | No guaranteed iteration order; `equals`/`hashCode` keys | General-purpose lookup; permits one null key and null values; not thread-safe. |
| `LinkedHashMap` | Predictable insertion order, or access order when configured | Stable iteration and LRU-style building blocks; not thread-safe by itself. |
| `TreeMap` | Sorted keys by natural order or comparator | Range and navigation queries; typically $O(\log n)$ operations. |
| `Hashtable` | No guaranteed iteration order; legacy synchronized map | Legacy code; individual synchronization does not make multi-step workflows atomic. |
| `ConcurrentHashMap` | No guaranteed iteration order; equality-based keys | Concurrent access and atomic per-key methods; rejects null keys and values. |
| `IdentityHashMap` | Key identity (`==`) rather than `equals` | Specialized identity-based algorithms; not a drop-in replacement for ordinary maps. |
| `WeakHashMap` | Equality-based keys held weakly | Entries may disappear after keys become otherwise unreachable; GC timing is nondeterministic. |

Common `HashMap` defaults are an initial capacity of 16 and a load factor of 0.75; `HashSet` has matching defaults because it is backed by a map. Legacy `Hashtable` commonly starts with capacity 11 and load factor 0.75. These are starting/resizing policies, not limits on the number of entries.

`HashMap` and `HashSet` performance depends on correct, stable `equals`/`hashCode` implementations. `TreeMap` and `TreeSet` use ordering comparison instead; if comparison returns zero for two keys/elements, the sorted collection treats them as equivalent even if `equals` says otherwise. Avoid mutating fields used for hashing or ordering while an object is stored in such a collection.

### Sorting with natural and alternate orders

`Comparable<T>.compareTo` defines a type's natural order. `Comparator<T>.compare` supplies an external order, allowing multiple policies without changing the model class. A negative result means the first value sorts before the second, zero means equivalent for that ordering, and a positive result means after. `Collections.sort` sorts a `List`; `Collections.reverse` reverses its current order. `List.sort` is also available.

```java
students.sort(Comparator.comparingInt(Student::getId));
employees.sort(Comparator.comparingDouble(Employee::getSalary).reversed());
employees.sort(Comparator.comparing(Employee::getName)
		.thenComparingInt(Employee::getId));
```

Implement comparisons with `Integer.compare(a, b)`, `Comparator.comparingInt`, or other comparator factories rather than `a - b`; subtraction can overflow and return the wrong ordering. Comparators should be transitive and consistent. Consistency with `equals` is especially important when the comparator is used by `TreeSet` or `TreeMap`, because comparison equality determines uniqueness there.

### Iteration, modification, and concurrency semantics

Many ordinary collection iterators are *fail-fast*: they may throw `ConcurrentModificationException` after a structural modification outside the iterator. This is best-effort bug detection, not a thread-safety guarantee; code must not rely on the exception being thrown. To remove during a single-threaded traversal, use `Iterator.remove()` or `removeIf` where appropriate. Alternatively, collect changes and apply them after traversal.

“Fail-safe” is informal terminology, not a Java collection category. `CopyOnWriteArrayList` iterators traverse a snapshot captured when the iterator is created, so later changes are not visible through that iterator. `ConcurrentHashMap` iterators are weakly consistent: they may reflect some concurrent updates, do not throw `ConcurrentModificationException` for those updates, and are not an atomic snapshot. Choose based on the consistency the algorithm requires.

### Identity-based and weak-key maps

`HashMap` compares keys using `hashCode` and `equals`; `IdentityHashMap` compares key references with `==`. For example, two distinct `new String("key")` objects are equivalent in a `HashMap` but separate keys in an `IdentityHashMap`. Use identity semantics only when object identity is intentionally part of the key contract.

`WeakHashMap` weakly references its keys, allowing an entry to be removed after the key is no longer strongly reachable elsewhere. Collection is nondeterministic, so it is unsuitable when predictable eviction timing is required. A value that strongly references its own key can keep that key reachable and prevent collection. Avoid demonstrations based on small boxed `Integer` keys because cached instances can have other strong references.

### Properties and configuration

`Properties` is a `java.util` class that extends `Hashtable` and is conventionally used for string-based configuration. It supports key/value text files through `load` and `getProperty`; prefer `setProperty` for string entries. Keeping configuration outside source code avoids recompilation for ordinary configuration changes, but a checked-in properties file must not contain real passwords, tokens, or other secrets. Use environment variables or a secret manager for sensitive values.

```java
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.Properties;

Properties properties = new Properties();
try (InputStream input = Files.newInputStream(Paths.get("application.properties"))) {
	properties.load(input);
}
String endpoint = properties.getProperty("service.endpoint");
String timeout = properties.getProperty("service.timeout", "5");
```

The lecture notes also list `Date`, `Calendar`, and `StringTokenizer` as adjacent `java.util` topics but provide no further treatment. For new date/time code, prefer `java.time` (available since Java 8); for tokenizing text, prefer `String.split`, `Scanner`, or a purpose-built parser depending on delimiter and quoting requirements.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
