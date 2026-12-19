# 10. HashMap / equals / hashCode

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. HashMap structure
HashMap stores entries in an array of bins and uses linked or tree structures for collisions. Hashing distributes keys across bins, and equals identifies an equal key within a bin. It supports average constant-time lookup while resizing when load increases. The implementation also handles null keys in a special stable bin.
**Mechanism / trade-off:** Arrays provide indexed access; bins resolve hash collisions and treeify degraded bins.
**Depth:** Junior: array and bins. Middle: collision. Senior: worst-case and hash quality.
**Pitfalls / follow-up:** Poor hashCode or mutable keys can break lookup correctness.

## 2. Bucket
A bucket is a bin in the HashMap table associated with a hash-derived index. It may contain one entry or several colliding entries. HashMap selects it using the key hash and table capacity. Equal keys must be compared through equals inside the selected bin.
**Mechanism / example:** Spread keys across enough bins to minimize bin length.
**Depth:** Junior: bin. Middle: hash spread. Senior: treeification.
**Pitfalls / follow-up:** “Bucket” is not an independent sorted structure.

## 3. Bucket selection
HashMap transforms the key hash and applies a mask against the current power-of-two table. It also mixes high hash bits to improve distribution for low-quality hash codes. The result identifies the bin where the key should be stored or found. Capacity changes remap entries during resize.
**Mechanism / trade-off:** Mixed high/low bits reduce poor distribution, while capacity remains power-of-two.
**Depth:** Junior: hash and index. Middle: perturbation. Senior: capacity and hash quality.
**Pitfalls / follow-up:** Returning a constant hash sends every key to one bin.

## 4. Collision
A collision occurs when two unequal keys have the same bucket index or relevant hash. It is normal and does not mean the map is broken. HashMap stores all matching-bin entries and uses equals to distinguish keys. Good hash quality minimizes expected bin length.
**Mechanism / example:** Unequal strings can share a hash and resolve by content equality.
**Depth:** Junior: same bin. Middle: equals. Senior: adversarial hash.
**Pitfalls / follow-up:** Hash collisions are allowed, but poor distribution degrades performance.

## 5. Collision handling
HashMap chains entries in a bin and may convert a sufficiently large bin to a tree in modern Java. Equals determines whether an existing key matches the lookup key. Hash code usually narrows the candidate bin, while equals confirms identity. This structure preserves correctness and improves worst-case lookup for poor distributions.
**Mechanism / trade-off:** Linked bins are compact; tree bins improve lookup after severe collision.
**Depth:** Junior: chain. Middle: tree threshold. Senior: tie to hash quality.
**Pitfalls / follow-up:** Tree conversion does not repair broken equals or mutating keys.

## 6. Eight elements threshold
A bin may be converted to a tree after it reaches eight entries and the table is sufficiently large. The threshold is an implementation optimization, not a guaranteed public contract. Tree nodes provide better search complexity in a heavily colliding bin. Other bins remain unchanged.
**Mechanism / trade-off:** Trees improve degraded bins but add node memory and replacement complexity.
**Depth:** Junior: threshold. Middle: implementation. Senior: JDK internals.
**Pitfalls / follow-up:** Do not design application behavior around the exact threshold as a language API.

## 7. equals/hashCode contract
Equal objects must return equal hash codes, while unequal objects may share a hash. HashCode is used to find candidate buckets and equals confirms content equality. Both methods must remain consistent, deterministic, and based on stable fields. Violating the contract makes HashMap and HashSet unreliable.
**Mechanism / example:** Two users with the same ID should both equal and return the same hash.
**Depth:** Junior: equal hash. Middle: stable fields. Senior: domain identity.
**Pitfalls / follow-up:** Collisions are expected; unequal hashes are not required.

## 8. Equal objects and hashCode
If `a.equals(b)` is true, `a.hashCode()` and `b.hashCode()` must be equal. HashMap may store equal objects in different buckets if they return different codes. The lookup can then fail because equals is never called across buckets. Implement both methods from the same immutable fields.
**Mechanism / trade-off:** The hash narrows candidates; equals determines equality.
**Depth:** Junior: contract. Middle: implement methods. Senior: identity and records.
**Pitfalls / follow-up:** IDE-generated methods are preferable to manually inconsistent formulas.

## 9. Same hash != equal
Unequal objects are allowed to return the same hash code. A hash code is an imperfect discriminator, not a unique identifier. HashMap resolves the collision using equals. A constant hash is legal but causes poor performance.
**Mechanism / example:** Many strings can share a bin yet differ by equals.
**Depth:** Junior: collision. Middle: distribution. Senior: adversarial input.
**Pitfalls / follow-up:** Do not compare hashCode values as proof of equality.

## 10. Override equals only
Overriding equals without overriding hashCode usually keeps different inherited hash codes for two logically equal instances. HashMap can place them in separate bins, so lookup fails. The class breaks the general equals/hashCode contract. Add a hashCode based on the same stable fields.
**Mechanism / example:** Two equal IDs get different Object.hashCode values and different buckets.
**Depth:** Junior: broken contract. Middle: fix hash. Senior: custom identity.
**Pitfalls / follow-up:** HashSet deduplication will also fail.

## 11. Override hashCode only
Overriding hashCode without overriding equals leaves object identity as the equality rule. Equal logical objects will remain unequal even if they share a hash. The map may find the same bin but equals will reject the key. Implement both methods consistently.
**Mechanism / trade-off:** Hash is needed for bucket selection, but equals defines content match.
**Depth:** Junior: broken duplicate. Middle: implement equals. Senior: identity semantics.
**Pitfalls / follow-up:** Hash only is insufficient for HashMap key lookup.

## 12. Mutable HashMap key
A mutable key should never change fields used by equals or hashCode while stored. The entry can move logically but remain in its original bin. Later lookup uses the new hash and misses the old entry. Prefer immutable IDs or value objects.
**Mechanism / example:** Remove an entry, mutate the key, or reinsert it only with a controlled lifecycle.
**Depth:** Junior: no mutable key. Middle: remove/reinsert. Senior: stable domain key.
**Pitfalls / follow-up:** Mutating a key after insertion corrupts expected map behavior.

## 13. Changing a key
Changing a key's hash fields changes its bucket search position. HashMap does not reindex the entry on arbitrary object mutation. A lookup therefore computes the new index and misses the entry stored under the old index. In some cases iteration still reveals the unreachable entry.
**Mechanism / trade-off:** Reinsert after mutation or use immutable keys.
**Depth:** Junior: misses. Middle: reindex. Senior: key ownership.
**Pitfalls / follow-up:** A mutable key can appear in iteration but be missing from get.

## 14. Key requirements
A key needs stable, consistent equals and hashCode implementations and preferably immutable fields. Equality should be symmetric and reflect a clear domain identity. Hash codes should distribute reasonably. These requirements make lookup, deduplication, and serialization behavior predictable.
**Mechanism / trade-off:** Records or immutable value classes are ideal key candidates.
**Depth:** Junior: stable hash. Middle: equals contract. Senior: distributed identity.
**Pitfalls / follow-up:** Mutable nested fields require deep immutability or copy ownership.

## 15. String key
String is immutable and defines content-based equals and hashCode. It is therefore a safe HashMap key for ordinary text values. Hash calculation is cached in modern implementations for reuse. String identity should still not replace equals semantics.
**Mechanism / example:** `map.get("Ada")` finds a `String` key with equal content regardless of object identity.
**Depth:** Junior: safe key. Middle: content hash. Senior: pool and memory.
**Pitfalls / follow-up:** Locale normalization and case sensitivity are application concerns.

## 16. Load factor
Load factor is the threshold density used before table resize, defaulting to 0.75. It balances memory overhead against expected collision length. A low load factor reduces collisions and resize frequency but consumes more memory. A high factor saves memory but may increase lookup cost.
**Mechanism / trade-off:** Threshold is capacity × load factor.
**Depth:** Junior: default. Middle: tuning. Senior: known workload.
**Pitfalls / follow-up:** Load factor is not the only factor in worst-case hash quality.

## 17. Capacity
Capacity is the current table bucket count, usually a power of two. It is separate from the number of entries and grows during resizing. Initial capacity helps avoid repeated rehash for known-size maps. It is automatically expanded, but setting it correctly can reduce allocation churn.
**Mechanism / example:** For 100 entries at 0.75, a capacity of 256 may leave space for growth.
**Depth:** Junior: bucket count. Middle: initial capacity. Senior: sizing formula.
**Pitfalls / follow-up:** Capacity is rounded by the implementation and not a fixed entry limit.

## 18. Rehashing trigger
HashMap resizes when size exceeds capacity × load factor or when bin structure requires it. It creates a new table and reallocates entries to new bucket indices. Rehashing may be triggered by put operations; it is not a periodic background task. Pre-sizing reduces the trigger count.
**Mechanism / trade-off:** Resize improves lookup but costs allocation and copying.
**Depth:** Junior: threshold. Middle: expected map size. Senior: latency spikes.
**Pitfalls / follow-up:** Rehashing does not invalidate key equals/hash contracts.

## 19. Rehashing effect
Rehashing doubles table capacity and moves every entry to a potentially different bin. Internal hash distribution improves the average bin length. Iteration order can change, so the map should not be ordered by table iteration. Concurrent writes cannot safely use this process.
**Mechanism / example:** A 16-bucket table becomes 32 and reindexes keys.
**Depth:** Junior: resize. Middle: table change. Senior: concurrency and latency.
**Pitfalls / follow-up:** HashMap iteration order is unspecified and should not be relied on.

## 20. get/put complexity
HashMap get and put are average O(1) when hashes distribute well and keys have stable contracts. They involve index lookup, equality checks, and optional bin traversal. Tree bins improve worst-case large-collision lookup. Resize operations are amortized rather than individual operation complexity.
**Mechanism / trade-off:** Good hash quality makes candidate bins short.
**Depth:** Junior: average O(1). Middle: worst-case. Senior: adversarial hash.
**Pitfalls / follow-up:** Hash quality and mutability matter more than expected Big-O in real workloads.

## 21. When O(n)
HashMap lookup can degrade toward linear if many keys land in one bin or have poor hash distribution. Broken equals/hashCode can also cause unusual behavior. Modern tree conversion limits some worst cases, but pathological or adversarial keys remain a concern. Pre-sizing and good key hashes prevent it.
**Mechanism / example:** Constant hash causes long-chain traversal until tree conversion.
**Depth:** Junior: poor hash. Middle: bins. Senior: adversarial attack.
**Pitfalls / follow-up:** Tree bins do not solve the constant-hash denial-of-service without careful key design.

## 22. Multi-threaded HashMap
Plain HashMap is not thread-safe and can lose updates or corrupt internal state under concurrent mutation. Use ConcurrentHashMap for concurrent key-value operations or synchronize both reads and writes if compound atomicity is required. A `Collections.synchronizedMap` wrapper protects calls but not compound operations without external lock. Never publish one while constructing it unsafely.
**Mechanism / trade-off:** ConcurrentHashMap supports concurrent reads and atomic methods; synchronization is more coarse.
**Depth:** Junior: use concurrent map. Middle: compound operations. Senior: weakly consistent iteration.
**Pitfalls / follow-up:** Iterators are weakly consistent and may not reflect all modifications.

## 23. ConcurrentHashMap
ConcurrentHashMap is a thread-safe map designed for concurrent reads and writes. It uses lock-free read strategies and synchronized or atomic bin-level updates. Individual methods such as `putIfAbsent`, `compute`, and `merge` provide atomic operations. Compound logic across multiple keys still needs an explicit domain-level design.
**Mechanism / trade-off:** Fine-grained concurrency improves throughput but iterators are weakly consistent.
**Depth:** Junior: thread-safe. Middle: atomic methods. Senior: iteration semantics.
**Pitfalls / follow-up:** Null keys and values are disallowed.

## 24. Null key
HashMap permits one null key by storing it in a dedicated bucket. HashMap lookup can distinguish null from absent. Null-key support is convenient but may hide missing configuration or violate domain validation. ConcurrentHashMap disallows null keys.
**Mechanism / trade-off:** Null key is supported, but null input semantics should be explicit.
**Depth:** Junior: one null. Middle: semantic validation. Senior: API compatibility.
**Pitfalls / follow-up:** Hashtable and ConcurrentHashMap differ from HashMap on null support.

## 25. Null value
HashMap permits multiple null values because null is not used to distinguish key equality. `get` returning null cannot distinguish a missing key from a stored null, so `containsKey` may be needed. ConcurrentHashMap disallows null values for ambiguity. Domain APIs often prefer Optional or absence.
**Mechanism / trade-off:** ContainsKey clarifies presence.
**Depth:** Junior: multiple null. Middle: presence. Senior: caching semantics.
**Pitfalls / follow-up:** Cache implementations often use null as a miss sentinel.

## 26. HashMap vs Hashtable
HashMap is unsynchronized, permits null keys and values, and is preferred for modern single-threaded or externally synchronized use. Hashtable is synchronized and disallows nulls, but its coarse locking is less scalable. ConcurrentHashMap is usually preferred for concurrent access. Both have legacy and iteration differences.
**Mechanism / trade-off:** HashMap uses no default synchronization; Hashtable synchronizes methods.
**Depth:** Junior: sync and null. Middle: concurrency. Senior: migration.
**Pitfalls / follow-up:** Hashtable is legacy and should not be selected for performance just because it is thread-safe.

## 27. WeakHashMap
WeakHashMap uses weak references for keys, so entries can be removed when keys are otherwise unreachable and GC runs. It is useful for caches where key ownership is external and value cleanup is secondary. It is not a general LRU or strong cache. WeakHashMap is not thread-safe.
**Mechanism / trade-off:** GC can clear entries, but collection timing is nondeterministic.
**Depth:** Junior: weak key. Middle: cache. Senior: GC and reachability.
**Pitfalls / follow-up:** Weak key objects must not remain strongly referenced through other collections.

## 28. Initial capacity
Initial capacity estimates table size to reduce resize operations for known large maps. The constructor interprets it with load factor and rounds capacity. Oversizing wastes memory, while undersizing adds rehash cost. It is useful at service startup or when reading a known collection size.
**Mechanism / example:** Pre-size for 1 million entries to reduce repeated table growth.
**Depth:** Junior: performance. Middle: formula. Senior: memory trade-off.
**Pitfalls / follow-up:** Initial capacity alone does not improve hash quality or concurrency.

## 29. ArrayList vs HashMap
ArrayList is ordered and supports positional access and iteration, while HashMap is a key lookup structure with no reliable insertion-order contract. ArrayList lookup is O(n) for value search, while HashMap average lookup is O(1) for a stable key. Choose by access pattern and key uniqueness. Memory and iteration semantics differ too.
**Mechanism / trade-off:** Use ArrayList for lists and order; use HashMap for ID lookup.
**Depth:** Junior: lookup. Middle: complexity. Senior: cache and indexing.
**Pitfalls / follow-up:** A HashMap does not preserve List-like index behavior.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
