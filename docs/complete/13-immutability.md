# 13. Immutability

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. Immutable object
An immutable object has externally observable state that cannot change after construction. It protects invariants and avoids state updates through aliases. Such objects can be safely shared across threads when construction is safely published. Immutability is a behavior of the whole reachable state, not only of one field reference.
**Mechanism / trade-off:** Final fields and no mutators freeze object state, but mutable nested objects may still change.
**Depth:** Junior: cannot change. Middle: defensive copies. Senior: deep versus shallow design.
**Pitfalls / follow-up:** A getter returning a mutable collection can make an otherwise immutable class mutable through aliasing.

## 2. Advantages
Immutability simplifies reasoning because a validated object remains valid for its lifetime. It provides stable cache and hash behavior and allows broad sharing without synchronization. It also reduces race conditions and makes methods easier to test and retry. The trade-off is allocation cost for frequently modified values.
**Mechanism / example:** Immutable configuration can be shared across threads and caches safely.
**Depth:** Junior: stable state. Middle: cache and concurrency. Senior: persistent structures.
**Pitfalls / follow-up:** Immutability does not remove all design complexity when nested state or external resources are mutable.

## 3. Create immutable class
An immutable class is final or safely constructed, its fields are private and final, and it exposes no mutating methods. Constructor inputs are validated and mutable references are defensively copied. Getters either avoid exposing mutable internals or return copies or immutable views. Inheritance must not allow a subclass to weaken guarantees.
**Mechanism / example:** Copy an input array, validate fields, and expose a copied array or read-only collection.
**Depth:** Junior: final fields and no setters. Middle: defensive copy. Senior: deep immutability and subclassing.
**Pitfalls / follow-up:** `final` alone does not make mutable referenced objects immutable.

## 4. Why String is immutable
`String` is immutable so that its content remains stable after construction and can be shared safely. Hash codes, security-sensitive values, and cache keys benefit from stable state. The JVM can therefore intern, copy, or optimize strings without altering user-visible values. It also removes synchronization from many read operations.
**Mechanism / trade-off:** Concatenation creates new strings or builder-backed temporary storage instead of changing existing content.
**Depth:** Junior: no mutation methods. Middle: sharing and hash stability. Senior: memory and intern behavior.
**Pitfalls / follow-up:** String reflection hacks are unsupported and unsafe.

## 5. Consequences
Strings allow safe sharing and stable hash computations, but repeated concatenation can allocate many intermediate objects. The JVM optimizes many expressions and modern storage internally, yet loops should use `StringBuilder`. Immutable strings cannot be modified once created, so all transformations create new values. This is a good fit for configuration, identifiers, and text keys.
**Mechanism / example:** Use `StringBuilder` for a large loop and `String` for the final immutable result.
**Depth:** Junior: new objects. Middle: builder. Senior: deduplication and pool impact.
**Pitfalls / follow-up:** Compiler optimization does not guarantee efficient concatenation in every loop or plugin.

## 6. Thread safety
Immutable objects are inherently safe for concurrent reads because their state cannot change after safe publication. They do not require locks for access or repeated validation. Methods can be called concurrently without mutating shared state. The object still needs correct construction and safe publication by the surrounding application.
**Mechanism / trade-off:** Immutable configuration can be shared across threads, but mutable dependencies inside a method remain synchronized concerns.
**Depth:** Junior: no synchronization. Middle: publication. Senior: immutability plus JMM.
**Pitfalls / follow-up:** A mutable static reference or lazy cache can undermine the thread safety of an immutable value.

## 7. final and immutability
The `final` keyword prevents reassignment of a field, but it does not prevent the referenced object from being mutated. It is therefore useful but insufficient for a complete immutability guarantee. Component objects and collections must also be immutable or copied. The constructor must safely publish final fields for thread visibility.
**Mechanism / example:** `final List<String> items` cannot change reference but `items.add` may change content.
**Depth:** Junior: final reference. Middle: deep copy. Senior: JMM and safe publication.
**Pitfalls / follow-up:** Final fields can reference arrays or mutable custom objects that expose change.

## 8. final sufficient?
No, `final` only prevents reassignment of the field; it does not freeze object graphs. A final `Date`, array, list, or custom mutable object can still change. Full immutability requires immutable referenced types or defensive copies. It also requires no mutator methods that can alter internal state indirectly.
**Mechanism / trade-off:** Store `Instant` instead of mutable `Date`, or copy and wrap a collection.
**Depth:** Junior: no. Middle: defensive copy. Senior: deep structural ownership.
**Pitfalls / follow-up:** Reflection can bypass normal field rules but is unsupported as an immutability mechanism.

## 9. Mutable field references
Mutable field references should be copied when accepted in a constructor and when returned to callers. The class should own an immutable representation or expose read-only operations that cannot mutate it. Internal caches may be mutable but must not be externally observable or unsafe. The copy scope depends on whether shallow or deep immutability is required.
**Mechanism / example:** Copy a `byte[]` on construction and return a copy or expose read-only views.
**Depth:** Junior: defensive copy. Middle: shallow/deep. Senior: graph ownership.
**Pitfalls / follow-up:** Copying once is insufficient if a nested mutable object is still returned or aliased.

## 10. Defensive copy
A defensive copy duplicates mutable input or output state before crossing an object's trust boundary. It prevents callers or producers from changing internal state after the copy is made. The copy must be deep where nested mutability exists. Defensive copying can increase allocation but provides strong encapsulation.
**Mechanism / example:** Constructor copies `new ArrayList<>(input)`, and getter returns `List.copyOf(items)`.
**Depth:** Junior: copy input. Middle: output copy. Senior: persistent or structural sharing.
**Pitfalls / follow-up:** A shallow copy of nested objects is still mutable from inside the outer object.

## 11. When defensive-copy
Defensive copying is important at constructor boundaries, getter boundaries, serialization adapters, and integration APIs that accept mutable objects. It is also needed for arrays and collections that could be changed after being passed. It may be unnecessary for trusted, explicitly immutable objects or for performance-critical internals when ownership is documented. The trade-off is copying cost versus invariant safety.
**Mechanism / trade-off:** Copy at trust boundaries, but share immutable `Instant`, records, and primitive values freely.
**Depth:** Junior: constructors/getters. Middle: API boundaries. Senior: ownership and performance.
**Pitfalls / follow-up:** Copying huge graphs for every read can add latency and allocation pressure.

## 12. Protect collections
Use immutable collection factories or copies, and copy mutable inputs before storing them. Getters should return copies or unmodifiable views, though an unmodifiable view may change if the underlying source changes. Java 9 `List.copyOf` and `Map.copyOf` provide snapshot immutability. The implementation should document whether the collection is a snapshot or read-through view.
**Mechanism / example:** Store `List.copyOf(input)` and never expose the internal list.
**Depth:** Junior: immutable list. Middle: snapshot versus view. Senior: persistent collections.
**Pitfalls / follow-up:** `Collections.unmodifiableList(backingList)` is not deep and backing mutations remain visible.

## 13. unmodifiableList
`Collections.unmodifiableList` rejects modifications through that wrapper but does not copy or deep-freeze the backing list. If the backing list is later changed through another reference, the unmodifiable view reflects the change. It is useful for enforcing mutation at an API boundary but not for a full snapshot. `List.copyOf` is stronger for a true snapshot.
**Mechanism / trade-off:** Snapshot copy versus live wrapper depends on ownership and performance.
**Depth:** Junior: wrapper behavior. Middle: copyOf. Senior: structural sharing.
**Pitfalls / follow-up:** An unmodifiable wrapper does not make nested mutable objects immutable.

## 14. Shallow vs deep copy
A shallow copy duplicates the outer object but preserves references to nested mutable objects. A deep copy recursively duplicates mutable state and may be expensive or complex for shared graphs. The choice depends on what invariants must remain isolated. Immutable nested types eliminate the need for deep copying.
**Mechanism / example:** Copying a `List<Node>` shallowly copies list structure but not each `Node`.
**Depth:** Junior: outer versus nested. Middle: graph copying. Senior: ownership and serialization.
**Pitfalls / follow-up:** Deep copying object graphs may break identity links or include cycles.

## 15. Inherit immutable class
An immutable class is best kept final or carefully designed to prevent subclasses from introducing mutable state or overriding observable behavior. If the base is not final, getters and methods may become overridable and expose changing behavior. Interface modeling or composition can preserve polymorphism without weakening immutability. The safest approach depends on framework and serialization requirements.
**Mechanism / trade-off:** Final `UserValue` prevents subclass mutation, while interface `User` allows implementations with separate invariants.
**Depth:** Junior: make final. Middle: no overridable getters. Senior: verify extension safety.
**Pitfalls / follow-up:** Sealed types and records can provide controlled, extensible hierarchies.

## 16. Why immutable class may be final
A final immutable class prevents subclasses from overriding methods or adding mutable fields that invalidate base invariants. It simplifies the guarantee that all instances of the type remain unchanged. Records and value objects often use final or implicitly final types for this reason. Framework proxies can still complicate mapping and serialization.
**Mechanism / trade-off:** Final is a compile-time restriction, not a deep graph copy mechanism.
**Depth:** Junior: subclasses cannot mutate. Middle: safe getters. Senior: framework proxy constraints.
**Pitfalls / follow-up:** Final alone does not protect mutable components or overridden `equals` behavior.

## 17. Getter override in subclass
If an immutable superclass exposes overridable getters, a subclass could return mutable or changing state and violate assumptions. The caller may believe the field is stable while it is computed or replaced externally. This is why final classes or sealed hierarchies are common for strong immutability. Otherwise the class contract must explicitly allow dynamic getter behavior.
**Mechanism / example:** A subclass getter could return a mutable `List` or a new value on every call.
**Depth:** Junior: getter may change. Middle: final getters. Senior: substitutability.
**Pitfalls / follow-up:** Getter override is a deeper LSP risk than a setter because callers may cache values.

## 18. String pool
Interned strings may share canonical instances from a pool, while ordinary literals and runtime strings may differ in object identity. Pool sharing does not change content or equality behavior. Applications should use `equals`, not `==`, unless canonicalization is explicitly managed. `intern` has memory and reachability costs and is rarely needed for modern application cache keys.
**Mechanism / trade-off:** Interning may reduce duplicate value storage but increases global pool lifetime and lookup cost.
**Depth:** Junior: pool canonicalization. Middle: intern trade-off. Senior: heap and deduplication.
**Pitfalls / follow-up:** The pool is an implementation detail and should not determine object identity contracts.

## 19. Change String via reflection
Reflection is not a supported way to change `String` state and should not be used in normal code. It may access implementation fields, violate JVM assumptions, and differ across Java versions. The immutability guarantee is intentionally enforced for safe sharing and caching. There is no portable string mutation API.
**Mechanism / trade-off:** Replace a string reference with a new string instead of mutating the old object.
**Depth:** Junior: unsupported. Middle: use builder. Senior: Java security and JDK internals.
**Pitfalls / follow-up:** Reflection hacks can corrupt shared internals and break security assumptions.

## 20. Record and immutability
A record provides final components and compiler-generated value methods, making its component references fixed. It does not guarantee deep immutability for arrays or mutable objects held in components. Compact constructors can validate or normalize input, while defensive copies can protect nested state. Records are usually suitable for immutable or value-like data transfer.
**Mechanism / example:** `record Payment(Id id, Instant timestamp)` is stable if both components are immutable.
**Depth:** Junior: record components final. Middle: shallow/deep. Senior: framework and nested state.
**Pitfalls / follow-up:** A mutable `List` component makes a record mutable through that list.

## 21. Why java.time is immutable
Java's `java.time` classes represent value objects whose state does not change after creation. Operations such as plus or with return new instances instead of mutating existing values. This is consistent with time zone and calculation safety across threads. It also simplifies caching and validation.
**Mechanism / trade-off:** `Instant.plus(...)` returns a new instant, while a mutable `Calendar` modifies state.
**Depth:** Junior: immutable. Middle: thread-safe values. Senior: zones and calculations.
**Pitfalls / follow-up:** Formatters or locators can hold mutable configuration but individual temporal values remain immutable.

## 22. Cache advantages
Immutable objects are stable cache keys and values because their state cannot change after insertion. A cache does not need synchronization or defensive copies for a single immutable object read. Hash-based structures also remain stable. Expiration and eviction still require cache ownership logic.
**Mechanism / example:** Cache immutable `UserProfile` by tenant and ID, and replace it atomically on update.
**Depth:** Junior: stable key/value. Middle: cache invalidation. Senior: versioned caching.
**Pitfalls / follow-up:** A cache of mutable nested objects can become stale or corrupt through aliasing.

## 23. Performance
Immutability can reduce synchronization and enable sharing, but it may allocate more objects during frequent updates. It can improve cache locality only if the object lifetime and copying strategy are appropriate. Persistent structures avoid copying the whole graph and reduce allocation cost for updates. Performance should be measured with realistic workloads.
**Mechanism / trade-off:** A builder creates temporary mutable state, and a final immutable instance is published once.
**Depth:** Junior: sharing versus allocation. Middle: benchmark updates. Senior: persistent structures.
**Pitfalls / follow-up:** Replacing every mutable counter with a new immutable object can create excessive GC pressure.

## 24. Persistent data structures
Persistent data structures preserve old versions while a new version shares most of the unchanged structure. Each update creates a new node or root without mutating the original. They are useful for undo, concurrency, event state, and snapshot semantics. Implementation complexity and copy cost are higher than ordinary mutable collections.
**Mechanism / example:** A balanced persistent map copies only a path while sharing unchanged subtrees.
**Depth:** Junior: old value stays. Middle: structural sharing. Senior: libraries and complexity.
**Pitfalls / follow-up:** A library may use mutation internally or expose mutable iterators, so inspect API guarantees.

## 25. Disadvantages
Frequent updates can allocate many objects and increase GC work. Large immutable graphs require copying or persistent structures to avoid expensive reconstruction. Nested mutable state also complicates deep immutability and API ownership. The design should apply immutability where invariants and concurrency benefit outweigh allocation.
**Mechanism / trade-off:** Immutable configuration is cheap to share, while mutable counters and buffers are better for hot updates.
**Depth:** Junior: more allocations. Middle: choose state scope. Senior: persistent or copy-on-write design.
**Pitfalls / follow-up:** Immutability is not automatically faster and should not replace profiling.

## 26. Builder for immutable class
A builder holds temporary mutable state and validates the final configuration before constructing an immutable object. It is useful for many optional fields or complex validation. The immutable result has final fields and no setters, while the builder enforces a clean construction process. It avoids overloading constructors and partially valid objects.
**Mechanism / trade-off:** The builder can mutate while constructing, but it may expose a single fully initialized immutable instance.
**Depth:** Junior: builder pattern. Middle: validate build. Senior: copy and concurrency design.
**Pitfalls / follow-up:** A builder that mutates after build or exposes internal arrays weakens the result.

## 27. Immutable HashMap key
An immutable key has stable fields and stable `equals`/`hashCode`, so the HashMap can find it without a changed bucket. Records and value types can be good keys when nested components are also immutable. Mutable key fields must be forbidden or copied. HashMap lookup fails if the key's hash changes after insertion.
**Mechanism / example:** `record CustomerKey(long tenantId, String id) {}` is stable for mapping.
**Depth:** Junior: immutable key. Middle: equals/hashCode. Senior: serialization and key normalization.
**Pitfalls / follow-up:** String intern and mutable nested objects may affect key stability even when the outer class is final.

## 28. Mutable key
A mutable key can change hashCode or equality after insertion, leaving an entry in an old bucket and making it unreachable. HashMap lookup recomputes the current hash and searches a possibly different bucket. The entry may remain in memory but no longer be findable. Mutable keys should be prohibited or recreated only outside a map.
**Mechanism / trade-off:** Use immutable identifiers or remove the entry before changing key fields.
**Depth:** Junior: hash changes. Middle: remove/reinsert. Senior: custom stable key design.
**Pitfalls / follow-up:** Changing equality but not hashCode can also violate the equals/hashCode contract.

## 29. Collections in immutable classes
Store copies of mutable collection inputs and expose immutable snapshots or read-only views. A snapshot is stronger for immutable state, while a view should be documented as backed by a mutable source. Immutable factory collections prevent subsequent mutation through the wrapper. Nested elements should be immutable or copied according to deep immutability needs.
**Mechanism / example:** Store `List.copyOf(items)` and return that same immutable snapshot unless the collection is sensitive or huge.
**Depth:** Junior: copyOf. Middle: snapshot/view. Senior: persistent and structural sharing.
**Pitfalls / follow-up:** `unmodifiableList` alone does not freeze the backing collection or nested elements.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
