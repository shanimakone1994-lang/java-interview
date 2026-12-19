# 20. Records & Generics

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. What is Record and since when?
A record is a concise class form for modeling immutable data that is declared by naming its components. Java 16 delivered records as a standard language feature, after preview releases in earlier versions. The compiler supplies much of the repetitive constructor and value-method behavior, so records reduce boilerplate for DTO-like data. They are intended for values whose identity is determined by component state rather than for mutable services or entities.

**Mechanism / example:** `record Point(int x, int y) {}` generates a canonical constructor and accessors `x()` and `y()` plus `equals`, `hashCode`, and `toString`.

**Depth:** Junior: record syntax and purpose. Middle: compare generated methods. Senior: choose records while considering deep immutability and serialization/framework support.

**Pitfalls / follow-up:** A record component can itself be mutable, so “record is immutable” does not imply every reachable object is immutable.

## 2. Record vs regular class
A record is a final data carrier with final components, generated accessors, and value semantics, while a regular class has full control over constructors, inheritance, mutability, and method behavior. Records are excellent for stable value types and transport objects, but a regular class is preferable when validation, lifecycle, mutable state, or custom inheritance is central. Both can implement interfaces and expose methods, and neither form alone determines whether a design is good. The strongest distinction is that the compiler defines most record structure for consistency and concision.

**Mechanism / trade-off:** Records reduce generated code but cannot declare additional instance fields or extend another class. Regular classes require more boilerplate but support richer state machines.

**Depth:** Junior: list generated behavior. Middle: select record versus class. Senior: evaluate framework proxies, JPA, Jackson, and compatibility constraints.

**Pitfalls / follow-up:** Do not assume records are a substitute for every immutable class or a replacement for domain entities.

## 3. Can a record inherit or be extended?
A record cannot extend another class and cannot be extended by another record or class because records are implicitly final. Every record directly derives from `java.lang.Record`, while still being able to implement one or more interfaces. This restriction is intentional: it keeps generated value semantics and component state predictable. A regular class or interface hierarchy must be used when polymorphic inheritance is required.

**Mechanism / trade-off:** Interfaces provide polymorphism for records. Sealed interfaces can also limit implementations when the domain is closed.

**Depth:** Junior: record cannot be extended. Middle: use interfaces for behavior. Senior: model closed hierarchies with records and sealed types.

**Pitfalls / follow-up:** Do not confuse implementing an interface with extending a class or record.

## 4. Can records have methods?
Records may declare instance methods, static methods, nested types, and interface implementations. Instance methods can provide derived views or domain operations without storing extra state. Static factory methods can add validation or provide convenient construction paths, while static fields can serve as constants. Methods are useful, but a record should remain focused on a clear value rather than becoming a stateful service abstraction.

**Mechanism / example:** `double size()` can derive a value from component fields, and `static Point origin()` can provide a named constructor.

**Depth:** Junior: add simple methods. Middle: choose compact constructors and static factories. Senior: keep behavior cohesive and serialization-neutral.

**Pitfalls / follow-up:** Instance fields other than declared components are prohibited, and methods should not mutate external state unexpectedly.

## 5. Generated methods
The compiler generates the canonical constructor, component accessor methods, `equals`, `hashCode`, and `toString`. Equality compares the components, accessors use component names without a conventional `get` prefix, and `hashCode` is derived from the component values. The exact formatting of `toString` is stable enough for debugging but may not be suitable as a public API. The generated methods make data-oriented classes consistent and reduce the chance of forgetting one part of the value contract.

**Mechanism / trade-off:** Generated `equals` and `hashCode` keep component state aligned. Component changes are source changes and can affect serialized or hashed state.

**Depth:** Junior: identify generated methods. Middle: discuss equals/hashCode. Senior: assess binary compatibility and key stability.

**Pitfalls / follow-up:** Do not override generated `equals` casually, and avoid including mutable or sensitive fields in `toString`.

## 6. Can the canonical constructor be overridden?
The canonical constructor is not “overridden” like a method, but it may be explicitly declared with the same parameter types and names. It must initialize each component, although the compiler prevents the record author from leaving the component assignments implicit in a full constructor declaration. Explicit constructors are useful for validation and normalization. Compact constructors are a shorter alternative for the same component validation logic.

**Mechanism / example:** `Point { if (x < 0) throw ...; }` validates or normalizes components in a compact constructor.

**Depth:** Junior: constructors set components. Middle: implement validation safely. Senior: preserve invariants and consider deserialization/serialization.

**Pitfalls / follow-up:** Assigning the canonical components in a full constructor is required, while a compact constructor must not assign them explicitly.

## 7. What is a compact constructor?
A compact constructor is a record constructor form that omits both the parameter list and explicit component assignments. The code runs before the compiler automatically assigns the final component values, so it is ideal for validation or normalization. For example, a compact constructor can reject a null name or trim surrounding whitespace before assignment. It preserves the record's concise API while enforcing invariants at creation time.

**Mechanism / trade-off:** Compact syntax means no repeated parameter names. Full canonical constructor syntax is needed only when the author wants explicit assignment control or additional constructor logic.

**Depth:** Junior: explain syntax. Middle: normalize component values. Senior: align constructor invariants with Jackson and alternate constructors.

**Pitfalls / follow-up:** Assigning components inside a compact constructor is invalid, and throwing a broad exception can make deserializers behave poorly.

## 8. Static fields and methods
Records may declare static fields and static methods because those members belong to the record type rather than individual instances. Instance fields beyond the declared components are prohibited, preventing an accidental mutable part of the record. Static methods are useful for factories and conversions, and static constants can provide shared configuration. Static state should still be minimized because it is shared outside the record value and can undermine test isolation.

**Mechanism / trade-off:** `of(...)` can build a validated record while static constants avoid repeated allocation. Static mutable caches should be used only with explicit thread safety.

**Depth:** Junior: recognize allowed static members. Middle: use static factories. Senior: avoid hidden global state.

**Pitfalls / follow-up:** Non-static instance fields are not allowed, and static mutable collections can break clean value semantics.

## 9. Are record fields final?
Record components are implicitly final, and the compiler does not generate setters. They cannot be reassigned after construction, but the component types may reference mutable objects or arrays. Therefore, a record is value-oriented and immutable in its own references, but it is not automatically deeply immutable. Defensive copies and immutable component types are necessary for stronger guarantees.

**Mechanism / trade-off:** `record Range(List<Integer> values)` holds a mutable list even though the list reference is final. Copy and expose it carefully.

**Depth:** Junior: components are final. Middle: explain deep versus shallow immutability. Senior: enforce structural sharing and defensive copies.

**Pitfalls / follow-up:** Do not claim a record is deeply immutable if it contains a `List`, array, or mutable domain object.

## 10. Record as HashMap key
A record can be a `HashMap` key when its components have stable, immutable values and appropriate `equals` and `hashCode` behavior. The generated methods satisfy the hash contract across the components. Mutable nested components would allow a key to change hash behavior after insertion. A stable key is therefore a records-with-records or records-with-immutable-values problem, not merely a syntax feature.

**Mechanism / example:** `record UserKey(long tenantId, String username)` is suitable if both values never mutate.

**Depth:** Junior: generated equals/hashCode work. Middle: discuss mutable components. Senior: secure hash stability and serialization.

**Pitfalls / follow-up:** Arrays and mutable lists do not provide stable value equality automatically.

## 11. What are generics?
Generics are parameterized type declarations that let classes, interfaces, and methods operate safely over one or more compile-time types. A type parameter such as `T` allows an API to preserve the relationship between input and output instead of returning `Object`. They improve collection safety and reduce casts and accidental type mismatches. At runtime, generic parameters are subject to erasure, so generics are mainly a compile-time API and safety mechanism.

**Mechanism / example:** `List<String>` describes elements and prevents ordinary integer inserts during compilation.

**Depth:** Junior: generics remove casts. Middle: explain invariance and wildcards. Senior: reason about erasure and API evolution.

**Pitfalls / follow-up:** Generics do not make heterogeneous runtime data safe, and unchecked casts can bypass compiler guarantees.

## 12. Advantages of generics
Generics catch incompatible types at compile time instead of relying on casts that fail later at runtime. They make APIs self-documenting because the class or method signature describes both required and returned types. IDE tooling can perform more accurate completion and refactoring with generic signatures. Generics also reduce the repetition and uncertainty of `instanceof` checks and casts in application code.

**Mechanism / trade-off:** A generic cache returns `Optional<T>` or `T`, while a raw `Map` could return `Object` and hide mismatches.

**Depth:** Junior: explain compile-time safety. Middle: demonstrate type relationships. Senior: preserve generic signatures across library boundaries.

**Pitfalls / follow-up:** Type erasure and unchecked reflection can still allow runtime mismatches, so type-safe API design remains necessary.

## 13. Type erasure
Type erasure removes generic type arguments from runtime bytecode and replaces parameter types with `Object` or an applicable bound. This preserves JVM compatibility with pre-generics Java code and avoids a separate runtime class for every parameterization. It also means `List<String>` and `List<Integer>` share the same runtime `List` class and cannot be distinguished with a normal `instanceof` test. The compiler inserts casts and bridge methods where needed to preserve static behavior.

**Mechanism / trade-off:** A method `<T> T first(List<T>)` preserves static `T`; runtime cannot validate the erased `T` for every operation.

**Depth:** Junior: erasure replaces types. Middle: explain casts and bridge methods. Senior: handle reified types and reflection limitations.

**Pitfalls / follow-up:** Arrays and runtime type checks can expose generic erasure problems.

## 14. Array of generic type
Java cannot safely create `new T[]` or directly create a generic array whose exact runtime component type depends on the erased type parameter. Generic arrays would permit stores that bypass array covariance checks and could lead to `ArrayStoreException` or hidden heap pollution. Prefer collections or a method receiving `Class<T>` or an array factory with known reifiable types. Reflection can create the backing array, but it must be exposed carefully.

**Mechanism / trade-off:** `Collections` use runtime-insensitive invariance, while `Array.newInstance(componentType, size)` supplies a known reified component type.

**Depth:** Junior: cannot create `new T[]`. Middle: use collections or factories. Senior: analyze variance and heap-pollution risk.

**Pitfalls / follow-up:** `T[] array = (T[]) new Object[size]` is an unchecked cast and not a complete solution.

## 15. Bounded type parameters
A bounded type parameter restricts the possible arguments to a type or subtype of a declared bound. It allows the method or class to call methods declared by the bound while preserving the exact parameterized type. Bounds can be upper bounds, and at most one bound may be a class or interface starting the list. For example, `<T extends Number & Comparable<T>>` requires both capabilities.

**Mechanism / example:** `<T extends Number> T max(T a, T b)` can call `doubleValue()`, while `T` remains the input type.

**Depth:** Junior: bounds constrain types. Middle: explain multiple bounds. Senior: evaluate `Comparable<T>` versus `Comparable<? super T>`.

**Pitfalls / follow-up:** A broad bound like `Object` adds little safety, and a class bound must appear before interface bounds.

## 16. `<? extends T>` vs `<? super T>`
`<? extends T>` means the unknown type is `T` or a subtype, making the wildcard useful for reading `T`-compatible values. `<? super T>` means the unknown type is `T` or a supertype, making it useful for accepting `T` values as inputs. The types differ because Java generic types are invariant and wildcards express only a subset of safe operations. Reading and writing the same unknown wildcard type is therefore limited.

**Mechanism / example:** `copy(List<? super T> dest, List<? extends T> src)` writes `T` values into the destination and reads `T` values from the source.

**Depth:** Junior: explain reading versus writing. Middle: apply PECS. Senior: design fluent APIs and type transformations.

**Pitfalls / follow-up:** A wildcard does not let the compiler determine an exact unknown element type, so it blocks unrelated writes.

## 17. PECS
PECS means “Producer Extends, Consumer Super.” Use `extends` when a collection supplies values to the code and `super` when the collection accepts values from the code. This rule preserves type safety despite Java's invariant generic containers. It is especially useful for utility methods that copy, transform, or accumulate data.

**Mechanism / example:** For `copy(dest, src)`, source is a producer and destination is a consumer. `? extends T` and `? super T` express that role explicitly.

**Depth:** Junior: memorize PECS. Middle: implement copy or add-all. Senior: adapt PECS to generics in nested APIs.

**Pitfalls / follow-up:** PECS does not describe whether a data structure is immutable; it describes safe method parameter operations.

## 18. Primitive generic parameters
Java generics cannot use primitive types such as `int`, `boolean`, or `double` as type arguments. The corresponding wrappers `Integer`, `Boolean`, and `Double` are used instead, which introduces boxing and may add object and memory cost. Specialized APIs or primitive streams are available when primitive performance is important. A generic API is not always the best fit for hot numeric loops.

**Mechanism / trade-off:** `List<Integer>` boxes values, while `IntStream` supports primitive-focused operations.

**Depth:** Junior: primitives require wrappers. Middle: discuss boxing costs. Senior: choose specialization without fragmenting APIs.

**Pitfalls / follow-up:** Null wrapper values can introduce `NullPointerException` during unboxing.

## 19. Raw types
A raw type names a generic class or interface without supplying type arguments, for example `List` rather than `List<String>`. Raw types are retained for compatibility with legacy bytecode and libraries, not encouraged for new code. They disable or weaken compile-time element checks and may introduce unchecked conversions. Warnings and APIs should be cleaned so applications avoid raw types wherever possible.

**Mechanism / trade-off:** A raw collection can hold any object and requires casts. A parameterized collection preserves the intended element contract.

**Depth:** Junior: avoid raw types. Middle: identify warnings. Senior: migrate legacy generics while controlling API compatibility.

**Pitfalls / follow-up:** Raw types can conceal heap pollution and may hide source/binary incompatibilities.

## 20. `new T()`
A generic type parameter cannot normally be instantiated with `new T()` because its runtime class and constructor are erased. The compiler cannot know whether `T` is concrete, has a no-argument constructor, or is abstract. APIs should accept a `Supplier<T>`, a `Class<T>`, or a factory method that reifies construction. This also centralizes validation and exception handling around object creation.

**Mechanism / example:** `static <T> T create(Class<T> type)` can reflectively invoke the constructor, while a `Supplier<T>` avoids reflection.

**Depth:** Junior: erasure blocks `new T()`. Middle: use factories. Senior: hide reflection and enforce constructor contracts.

**Pitfalls / follow-up:** Reflection bypasses compile-time constructor guarantees and can break with modules or no-access policies.

## 21. `List<?>` vs `List<Object>`
`List<?>` is a list whose element type is unknown, so the compiler does not assume the elements are assignable to or from any one exact type. `List<Object>` explicitly declares that the list accepts `Object` elements and is invariant, but it is not a supertype of every `List<T>` due to invariance. `List<?>` is useful for methods that neither read into a specific type nor write a specific element. `List<Object>` is useful only when the list truly supports arbitrary objects.

**Mechanism / trade-off:** `size()` and iteration through `Object` are allowed for `List<?>`, but ordinary `add` operations are restricted.

**Depth:** Junior: distinguish wildcard and Object. Middle: explain invariance. Senior: design safe collection APIs.

**Pitfalls / follow-up:** `List<Object>` does not accept `List<String>` as an argument.

## 22. Generic-only overload ambiguity
Methods that differ only in type parameters or generic signatures may erase to the same runtime signature and cannot overload legally. For example, `add(List<String>)` and `add(List<Integer>)` collide after erasure because both become `add(List)`. This limits generic-only overloads and forces distinct method names or additional non-generic parameters. The JVM and compiler protect against type erasure ambiguities at bytecode level.

**Mechanism / trade-off:** Define `readStrings` and `readIntegers`, or use a generic method with a shared, clear contract.

**Depth:** Junior: type erasure creates conflicts. Middle: identify overload alternatives. Senior: preserve binary compatibility across libraries.

**Pitfalls / follow-up:** Variable erasure and unchecked bridges can make method ambiguity surprising in source and reflection.

## 23. Recursive type bound
A recursive type bound references the type parameter itself, commonly in `<T extends Comparable<T>>` or fluent builder patterns. It expresses that `T` has a comparable or self-type operation, not merely that it implements a broad interface. The pattern helps enforce that subclasses or implementations interact safely with their own type. It is useful but can be overly restrictive for natural implementations.

**Mechanism / example:** `class EnumLike<T extends EnumLike<T>>` or `<T extends Comparable<T>>` uses the exact subtype relationship.

**Depth:** Junior: recognize self-bounded syntax. Middle: implement generic algorithms. Senior: choose F-bounds only where they add safety.

**Pitfalls / follow-up:** A recursive bound can become complex and may exclude valid related types that should use `Comparable<? super T>`.

## 24. Generic inheritance
Generic inheritance is explicit: a class can implement `List<String>`, and a parameterized interface can extend another parameterized interface. However, `List<String>` is not a subtype of `List<Object>` because Java generics are invariant. Wildcards express controlled variance when needed, and subclass inheritance of concrete generic arguments can provide safe, specific APIs. The API should make the intended direction of type flow clear.

**Mechanism / trade-off:** `ArrayList<String>` is a subtype of `List<String>`, but not of `List<Object>`.

**Depth:** Junior: distinguish container class and element type. Middle: explain invariance. Senior: design covariant read APIs and safe methods.

**Pitfalls / follow-up:** Confusing generic inheritance with Java array covariance can lead to `List<Object>` and cast assumptions.

## 25. Bridge methods
A bridge method is a compiler-generated method that adapts an erased generic signature to the same method signature expected by a non-generic superclass or interface. It allows runtime dispatch to call the strongly typed implementation safely. Bridge methods are synthetic and generally should not be invoked or overridden directly. They are primarily a JVM mechanism for preserving polymorphism after type erasure.

**Mechanism / trade-off:** An implementation of `Comparable<String>.compareTo(String)` may receive a bridge `compareTo(Object)` that verifies and delegates.

**Depth:** Junior: bridge methods preserve polymorphism. Middle: inspect bytecode if needed. Senior: reason about binary compatibility and erasure.

**Pitfalls / follow-up:** A bridge method can be visible in reflection and IDE-generated code, but application logic should not depend on it.

## 26. Multiple bounds
A type parameter can have an upper bound that lists one class and multiple interfaces. Java syntax allows the class first, followed by interface types separated by `&`. The bound ensures all listed capabilities are available to generic methods. This is useful for algorithms that require both a data type and a behavioral contract.

**Mechanism / example:** `<T extends Number & Comparable<T>>` combines a numeric capability and ordering. The compiler can call both `Number` and `Comparable` operations.

**Depth:** Junior: multiple capabilities. Middle: place class bound first. Senior: design interoperability and avoid excessive constraints.

**Pitfalls / follow-up:** Interface bounds that conflict or duplicate capabilities can prevent type argument validation.

## 27. Singleton using Record
A record is a data carrier and is not a natural Singleton implementation because it has generated instance components and no conventional stateless, single-instance lifecycle guarantee. A service Singleton should normally be managed by an enum, Spring dependency injection, or another application container. A record can hold configuration or immutable values, but forcing one record instance to serve as global service state hides dependencies and complicates testing. The recommended design separates value records from singleton service components.

**Mechanism / trade-off:** Spring creates and manages the service bean lifecycle, while a record can carry a configuration value. Enum-based Singleton is useful only for a genuinely process-scoped singleton service.

**Depth:** Junior: records are not service Singletons. Middle: use DI or enum patterns. Senior: evaluate lifecycle, serialization, and test isolation.

**Pitfalls / follow-up:** Do not confuse one record instance for a JVM with an application container-managed dependency or thread-safe shared state.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
