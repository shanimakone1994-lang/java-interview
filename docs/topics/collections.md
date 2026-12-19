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

## 13. What are sequenced collections in Java 21?

Java 21 adds `SequencedCollection`, `SequencedSet`, and `SequencedMap`. They provide a consistent way to work with the first and last element, encounter order, and a reversed view.

```java
// List and LinkedHashSet preserve encounter order.
List<String> names = new ArrayList<>(List.of("Ada", "Grace", "Linus"));
SequencedCollection<String> sequenced = names;

sequenced.addFirst("Alan");
sequenced.addLast("Edsger");

String first = sequenced.getFirst(); // Alan
String last = sequenced.getLast();  // Edsger

SequencedCollection<String> reversed = sequenced.reversed();
System.out.println(reversed); // [Edsger, Linus, Grace, Ada, Alan]

SequencedSet<Integer> set = new LinkedHashSet<>(
    List.of(10, 20, 30)
);
set.addFirst(5);
set.removeLast();

SequencedMap<String, Integer> users = new LinkedHashMap<>();
users.putFirst("Ada", 1);
users.putLast("Grace", 2);

String oldestKey = users.firstEntry().getKey();
String newestKey = users.lastEntry().getKey();

Map<String, Integer> reversedMap = users.reversed();
```

Methods such as `getFirst()` and `getLast()` came to ordered collection types through these interfaces. `reversed()` is a live view, so changes to the view affect the original collection. `HashSet` and `HashMap` are not sequenced because they do not guarantee encounter order.

## 14. What does the collection hierarchy look like?

```mermaid
flowchart TD
    Iterable --> Collection
    Collection --> List
    Collection --> Set
    Collection --> Queue
    List --> ArrayList
    List --> LinkedList
    List --> Vector
    Set --> HashSet
    Set --> LinkedHashSet
    Set --> SortedSet
    SortedSet --> NavigableSet
    NavigableSet --> TreeSet
    Queue --> Deque
    Queue --> PriorityQueue
    Deque --> ArrayDeque
    Deque --> LinkedList
    Map -. separate root hierarchy .-> HashMap
    Map --> LinkedHashMap
    Map --> SortedMap
    SortedMap --> NavigableMap
    NavigableMap --> TreeMap
```

`Map` is not a subtype of `Collection`, even though it is included in the Collections Framework.

### Common hierarchy examples

```java
Collection<String> c = new ArrayList<>();
c.add("Ada");

List<String> list = new ArrayList<>();
list.add(0, "First");

Set<String> set = new LinkedHashSet<>();
set.add("A");
set.add("A"); // one element

Queue<String> queue = new ArrayDeque<>();
queue.offer("job-1");
String job = queue.poll();

Deque<String> stack = new ArrayDeque<>();
stack.push("task-1");
String task = stack.pop();

Map<String, Integer> map = new HashMap<>();
map.put("Ada", 42);
```

Prefer `ArrayDeque` over `Stack` for LIFO behavior and over `LinkedList` when only queue/deque operations are needed.

## 15. Which backing structure and size behavior does each collection use?

| Implementation | Internal structure | Typical initial capacity behavior | Growth or ordering behavior |
|---|---|---|---|
| `ArrayList<E>` | Object array | Empty at construction; JDK implementations begin with a shared empty array and allocate on first addition | Grows when full, usually around 1.5 times in OpenJDK; random access is fast |
| `Vector<E>` | Object array with synchronization | Common JDK implementation starts at 10 for its constructors | Capacity doubles by default when capacity increments are zero; legacy and slower in most cases |
| `LinkedList<E>` | Doubly linked nodes | No backing-array capacity; each element uses a node | Constant-time operations at the known ends, but poor cache locality |
| `HashSet<E>` | `HashMap<E, PRESENT>` internally | Default backing `HashMap` capacity is normally 16 buckets | Unique elements by `equals`/`hashCode`; no order guarantee |
| `LinkedHashSet<E>` | Hash table plus insertion/access-order doubly linked list | 16-bucket-like backing behavior from `HashMap` | Preserves insertion order, or access order if configured |
| `TreeSet<E>` | Red-black tree through `NavigableMap` | No fixed initial bucket size | Sorted, O(log n) operations |
| `EnumSet<E>` | Compact bit vector, often `RegularEnumSet` or `JumboEnumSet` | Depends on enum cardinality | Very memory-efficient for enum values |
| `ArrayDeque<E>` | Circular object array | JDK implementations commonly initialize about 16 slots | Grows by doubling and doubles as a power of two |
| `PriorityQueue<E>` | Binary heap array | JDK implementations commonly allocate about 11 elements | Heap-ordered, not sorted iteration |
| `HashMap<K,V>` | Bucket array plus linked bins or red-black trees | Default capacity is 16, default load factor 0.75 | Rehashes around 12 entries in a new/default map; treeifies large bins in many JDKs |
| `LinkedHashMap<K,V>` | Hash table plus doubly linked list | Same hash-bucket behavior as `HashMap` | Preserves insertion order or access order |
| `TreeMap<K,V>` | Red-black tree | No initial bucket count | Sorted keys, O(log n) operations |
| `EnumMap<K,V>` | Array indexed by enum ordinal | Sized for the enum's domain | Efficient and memory compact |
| `IdentityHashMap<K,V>` | Open-addressing table | Initial table size is implementation-specific | Uses reference identity (`==`) instead of `equals` |
| `ConcurrentHashMap<K,V>` | Bucket array, nodes, synchronized bins and internal tree nodes | Initial capacity 16 when a no-argument constructor is used | Resizes concurrently; large bins use tree nodes in modern JDKs |
| `CopyOnWriteArrayList<E>` | Immutable snapshot object array | Starts empty or copies an initial collection | Every mutation copies the array |

Exact allocation counts are implementation-dependent. Interview answers should explain logical capacity and growth, not claim an exact JDK implementation detail everywhere.

### `HashMap` growth example

```java
Map<String, Integer> map = new HashMap<>();
// Default: capacity 16, load factor 0.75
// Rehash may happen after threshold = 16 * 0.75 = 12 entries.
map.put("A", 1);
map.put("B", 2);

Map<String, Integer> sized = new HashMap<>(1000);
// Initial capacity is not a fixed 1000-bucket allocation.
// Java may round it to the next suitable power of two.
```

HashMap maintains a load-factor threshold. If a bin becomes too large, modern JDK implementations can convert the bin to a balanced tree to avoid very long collisions. For small maps, linked bins are usually cheaper.

## 16. `HashMap` versus `ConcurrentHashMap`

| Property | `HashMap` | `ConcurrentHashMap` |
|---|---|---|
| Thread safety | Not thread-safe | Designed for concurrent reads and writes |
| Null keys/values | Allows one null key and multiple null values | Does not allow null keys or values |
| Iteration | Fail-fast under structural mutation detected by a single-threaded iterator | Weakly consistent: concurrent changes may or may not appear |
| Compound operations | Check-then-act operations are not atomic | `putIfAbsent`, `compute`, `merge`, `computeIfAbsent` provide atomic updates |
| Locking model | No internal synchronization | Fine-grained internal synchronization and lock-free read techniques |
| Hashing | Bucket array; collisions use linked bins or trees | Bucket array; concurrent-safe nodes and bins, with trees for large bins |
| Typical use | Single-threaded or externally protected state | Shared concurrent application state |

```java
Map<String, Integer> unsafe = new HashMap<>();

ConcurrentMap<String, Integer> pageViews = new ConcurrentHashMap<>();

// Atomically increments a shared counter.
pageViews.compute("/orders", (key, current) ->
    current == null ? 1 : current + 1
);

// Atomically inserts only when no value exists.
pageViews.putIfAbsent("/health", 1);

// Unsafe pattern: use compute/merge instead.
Integer current = pageViews.get("/orders");
pageViews.put("/orders", current == null ? 1 : current + 1);
```

The last example can lose updates. `ConcurrentHashMap` makes individual operations atomic, but it does not make a sequence of unrelated operations atomic. For example, retrieving and updating a value with separate calls is not a transactional operation.

## 17. How can collections be used for caching?

### Small, single-instance bounded cache

A normal `HashMap` or `LinkedHashMap` can implement a small cache only when the application has explicit bounds and eviction rules.

```java
public final class TinyLruCache<K, V> {
    private static final int MAX_ENTRIES = 128;

    private final Map<K, V> values = new LinkedHashMap<>(16, 0.75f, true) {
        @Override
        protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
            return size() > MAX_ENTRIES;
        }
    };

    public synchronized V get(K key) {
        return values.get(key);
    }

    public synchronized void put(K key, V value) {
        values.put(key, value);
    }
}
```

This cache is LRU-like through access order, bounded by 128 entries, and synchronized. It does not provide TTL, distributed invalidation, metrics, or weak references.

### Thread-safe cache in a Java process

```java
ConcurrentMap<String, Product> products = new ConcurrentHashMap<>();

public Product getProduct(String id) {
    return products.computeIfAbsent(id, this::loadProduct);
}

private Product loadProduct(String id) {
    return productRepository.findById(id).orElseThrow();
}
```

`computeIfAbsent` is intended to atomically coordinate a missing key, but it may rerun when there are concurrent calls and the mapper must not block on a separate cache operation. For a production cache, use a dedicated library or distributed cache because TTL, eviction, memory bounds, metrics, and invalidation are not provided automatically by `ConcurrentHashMap`.

### Cache comparison

| Choice | Use it when | Limitations |
|---|---|---|
| `HashMap` | Short-lived, single-threaded data | No bounds, eviction, TTL, or thread safety |
| `LinkedHashMap` | Bounded FIFO/LRU-style in-process cache | Manual synchronization and no TTL by default |
| `ConcurrentHashMap` | Thread-safe small process-local cache | No eviction policy or TTL |
| Caffeine / Ehcache | JVM cache with TTL and eviction policy | Heap/accounting and cache invalidation still need design |
| Redis | Shared distributed cache | Network latency, serialization, failure, consistency, and key policy |

An unbounded cache is a common memory leak. Production cache design must define keys, maximum size, TTL, eviction policy, cache stampede protection, invalidation, hit/miss metrics, and behavior during cache failure.

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
