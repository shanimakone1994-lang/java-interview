# 02. Design Patterns

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. Design patterns
Design patterns are reusable solutions or vocabulary for recurring software design problems. They describe structure and collaboration rather than complete application code. Patterns improve communication and can hide trade-offs if overused. The problem and constraints should be clear before selecting a pattern.
**Mechanism / trade-off:** Pattern adds structure and indirection; it should solve a real change pressure.
**Depth:** Junior: reusable solution. Middle: compare. Senior: avoid overdesign.
**Pitfalls / follow-up:** A pattern without a problem is speculative complexity.

## 2. Pattern categories
Creational patterns manage object creation, structural patterns compose objects and interfaces, and behavioral patterns assign responsibility and communication. The categories help search and compare solutions. Some patterns span categories or framework mechanisms. Category alone does not prove suitability.
**Mechanism / example:** Factory is creational, Decorator structural, Strategy behavioral.
**Depth:** Junior: categories. Middle: examples. Senior: hybrid.
**Pitfalls / follow-up:** Naming a pattern is not a substitute for explaining the trade-off.

## 3. Singleton
Singleton ensures a class has one managed instance and provides controlled access. It is useful for one JVM-wide coordinator or resource, but hidden global state creates test and lifecycle problems. Spring and DI containers often provide singleton scope instead of implementing the pattern manually. Enum Singleton is a safe language implementation when a true singleton is necessary.
**Mechanism / trade-off:** One instance versus global mutable state.
**Depth:** Junior: one instance. Middle: enum. Senior: container lifecycle.
**Pitfalls / follow-up:** Singleton is often overused when a dependency object is sufficient.

## 4. Thread-safe Singleton
Thread-safe Singleton creation can use eager initialization or enum Singleton. Lazy initialization can use the initialization-on-demand holder idiom for safe deferred creation. Older double-checked locking requires volatile and careful implementation. Modern DI containers can manage one bean instance more clearly.
**Mechanism / example:** Enum instance is initialized once by the JVM.
**Depth:** Junior: eager/enum. Middle: holder. Senior: lifecycle.
**Pitfalls / follow-up:** Synchronizing every `getInstance` call is safe but unnecessarily slow.

## 5. Double-checked locking
Double-checked locking checks a volatile instance outside synchronization and synchronizes only once for creation. It was historically error-prone before `volatile` semantics were reliable. It avoids repeated synchronization but adds subtle code. Enum or holder patterns are simpler in Java.
**Mechanism / trade-off:** Fast lookup after initialization with one safe creation section.
**Depth:** Junior: double check. Middle: volatile. Senior: JMM.
**Pitfalls / follow-up:** Do not omit volatile or implement it from memory.

## 6. Singleton problems
Singletons hide dependencies, create global mutable state, and make testing and parallelism more difficult. They can retain lifecycle or context resources and complicate serialization or class loading. They may become a bottleneck or a broad API. A container-managed singleton is often safer than custom static state.
**Mechanism / trade-off:** Convenience versus coupling.
**Depth:** Junior: global. Middle: testing. Senior: lifecycle.
**Pitfalls / follow-up:** Singleton scope does not protect mutable fields by itself.

## 7. Factory Method vs Abstract Factory
Factory Method lets subclasses override creation of one product, while Abstract Factory creates a family of related products behind a factory interface. Factory Method is extensible around inheritance, and Abstract Factory provides coordinated implementations. Both hide construction details. Use only when creation varies independently of product use.
**Mechanism / example:** FactoryMethod creates `Transport`; AbstractFactory creates `UI` and `Button` families.
**Depth:** Junior: distinction. Middle: examples. Senior: platform.
**Pitfalls / follow-up:** An Abstract Factory can become too broad if product families are unrelated.

## 8. Builder
Builder separates complex object construction from representation and lets code validate before creation. It is useful for many optional fields or invariant-heavy objects. It can also preserve an immutable final result. The pattern adds a temporary mutable object.
**Mechanism / example:** `Order.builder().customer(...).items(...).build()`.
**Depth:** Junior: optional fields. Middle: validation. Senior: immutability.
**Pitfalls / follow-up:** A builder may expose mutable internals after build if not copied.

## 9. Prototype
Prototype creates a new object by cloning a configured instance. It is useful for expensive setup or variations based on a template. Java `clone` or copy factories may implement it, but deep copying requires care. A copy constructor or immutable wither method can be clearer.
**Mechanism / trade-off:** Clone configuration versus construct and customize.
**Depth:** Junior: clone. Middle: deep copy. Senior: serialization.
**Pitfalls / follow-up:** Shallow clone can share mutable nested state unexpectedly.

## 10. Strategy
Strategy defines interchangeable algorithms behind a common interface and selects one at runtime or construction. It reduces type switches and enables testing. Spring beans or enums can serve as strategies. The strategy should own one cohesive behavior.
**Mechanism / example:** `PricingStrategy` selects standard or promotional pricing.
**Depth:** Junior: interface. Middle: DI. Senior: plugin.
**Pitfalls / follow-up:** A strategy for two fixed branches may be unnecessary.

## 11. Observer
Observer allows publishers to notify registered subscribers of events or state changes. It decouples source and reaction but requires lifecycle and error handling. In Java it can use listeners, event buses, or reactive streams. Delivery can be synchronous or asynchronous.
**Mechanism / trade-off:** Loose coupling versus event ordering and failure.
**Depth:** Junior: publish/subscribe. Middle: lifecycle. Senior: distributed events.
**Pitfalls / follow-up:** Forgotten listener removal can retain objects and leak memory.

## 12. Decorator vs inheritance
Decorator adds behavior by wrapping an object that implements the same interface. Inheritance creates an is-a hierarchy and adds behavior statically. Composition is more flexible and avoids deep class combinations. Decorators can stack multiple behaviors.
**Mechanism / example:** Wrap a data source with logging or compression decorators.
**Depth:** Junior: wrapping. Middle: stacking. Senior: contracts.
**Pitfalls / follow-up:** Too many decorators obscure call flow and exceptions.

## 13. State vs Strategy
State changes internal behavior as an object lifecycle transitions, often through context and state classes. Strategy selects interchangeable algorithms without necessarily representing a state machine. State moves can trigger transitions, while Strategy methods perform a chosen policy. The intent differs even if implementation resembles delegation.
**Mechanism / example:** Order state transitions versus tax strategy.
**Depth:** Junior: distinction. Middle: implementation. Senior: transitions.
**Pitfalls / follow-up:** State enum plus switches can be simpler for a tiny machine.

## 14. Proxy types
Proxy patterns include virtual proxies for lazy loading, remote proxies for network calls, protection proxies for authorization, and cache or smart-reference proxies for cross-cutting behavior. A proxy has the same role as its target and adds behavior. Spring uses proxies for transaction and cache advice. Proxies can change identity and self-call behavior.
**Mechanism / trade-off:** Interception vs direct target.
**Depth:** Junior: wrapper. Middle: types. Senior: JDK/CGLIB.
**Pitfalls / follow-up:** Final methods and private calls can bypass proxy advice.

## 15. Iterator
Iterator provides sequential traversal without exposing collection implementation. It supports hasNext/next and optional removal. Java also has enhanced for and streams. Iterators can be snapshot or fail-fast depending on collection.
**Mechanism / trade-off:** Encapsulation versus live view.
**Depth:** Junior: traverse. Middle: remove. Senior: fail-safe.
**Pitfalls / follow-up:** Mutating a collection during iteration is unsafe unless iterator APIs support it.

## 16. Anti-patterns
Common anti-patterns include God objects, spaghetti control flow, copy-paste inheritance, singleton abuse, and using one pattern as a golden hammer. They increase coupling and make change or testing harder. Refactor by identifying responsibilities and stable abstractions. An anti-pattern name should lead to a concrete fix.
**Mechanism / example:** Split a God service and replace broad switch logic with strategy or polymorphism.
**Depth:** Junior: recognize. Middle: refactor. Senior: architecture.
**Pitfalls / follow-up:** A pattern implementation can itself become over-engineered.

## Pattern selection and practical reference

The pattern examples below expand the catalog without adding duplicate numbered interview questions. They are design tools, not mandatory architecture. Start with the change or complexity you need to isolate, then choose the simplest implementation that preserves the required behavior.

![Design pattern selection by the type of change to isolate](../../assets/diagrams/design-pattern-selection.svg)

### Creational patterns

| Pattern | Intent and good fit | Java / framework connection | Main caution |
| --- | --- | --- | --- |
| Singleton | One application-wide instance when that lifecycle is genuinely required | Enum singleton; initialization-on-demand holder; container-managed singleton scope | Global mutable state harms testing and concurrency; a pool is usually managed by a dedicated library/container, not implemented as a hand-written singleton. |
| Factory Method | Let a creator subtype or implementation choose one product type | Framework extension points and provider methods | A simple factory conditional is not automatically the GoF Factory Method pattern. |
| Abstract Factory | Create compatible families of related objects behind one factory contract | Theme-specific UI controls or cloud/provider-specific clients | Avoid one giant factory for unrelated product families. |
| Builder | Assemble an object with required and optional values while validating invariants | Immutable request/configuration objects; fluent builders | Copy mutable inputs; do not expose credentials in `toString()` or logs. |
| Prototype | Create configured copies from an existing template | Copy constructors or explicit copy methods | Define shallow/deep-copy semantics; Java's `Cloneable` mechanism is often less clear than an explicit copy API. |

### Structural patterns

| Pattern | Intent and good fit | Java / framework connection | Main caution |
| --- | --- | --- | --- |
| Adapter | Translate one interface/data contract to another expected by a client | `InputStreamReader` adapts bytes to characters; integration adapters wrap legacy APIs | Validate units, encoding, nullability, and error mapping during conversion. |
| Decorator | Add responsibilities by wrapping the same component interface | Java I/O streams; servlet/security filter chains | Wrapper order changes behavior; too many layers can obscure failures. |
| Facade | Offer a simpler operation over a coordinated subsystem | A checkout application service can coordinate inventory, payment, and shipping APIs | Do not mistake a facade for a distributed transaction; use workflow/state tracking for cross-service failure and compensation. |
| Proxy | Control access to a subject while preserving its interface | Spring AOP, transaction/cache proxies, ORM lazy-loading proxies | Proxy boundaries matter; self-invocation may bypass proxy advice, and authorization must not rely solely on a public gateway. |
| Composite | Treat a leaf and a tree of components uniformly | File/directory trees, UI component hierarchies | Recursive traversal needs cycle/depth safeguards if graphs can be malformed. |

### Behavioral patterns

| Pattern | Intent and good fit | Java / framework connection | Main caution |
| --- | --- | --- | --- |
| Strategy | Swap a cohesive algorithm without a large conditional | `Comparator`, pricing policies, compression or validation policies | Keep each strategy's contract consistent; a few fixed branches may be simpler as a switch. |
| Observer | Notify subscribers about an in-process event or state change | Listener APIs, Spring application events, UI events | Define synchronous/asynchronous delivery, error isolation, ordering, and listener lifecycle. Distributed messaging adds delivery and duplication concerns. |
| Command | Represent an action as data that can be queued, logged, retried, or undone | Job queues, editor actions, task dispatch | Undo requires enough prior state; retries need idempotency and authorization checks. |
| State | Delegate behavior to state-specific objects as an entity transitions | Order lifecycle or protocol state machine | Define legal transitions and persist state when recovery across process restarts is required. |
| Template Method | Fix an algorithm skeleton while subclasses implement selected steps | Framework lifecycle hooks; JDBC helper templates | Prefer composition/strategy when subclass variation creates fragile inheritance. |

The PDF also references Chain of Responsibility and related patterns in its takeaways. A chain passes a request through ordered handlers until one handles it or the chain ends; servlet filters and middleware are common examples. Kafka dead-letter routing is a failure-handling technique, not by itself a Chain of Responsibility implementation. Likewise, producer/consumer messaging is not necessarily the Observer pattern: use Observer for in-process subscription semantics and describe broker delivery, durability, and consumer groups separately.

### Applying patterns in Spring and Java systems

Spring uses or enables familiar design ideas: dependency injection reduces ad-hoc construction and global Singleton use; bean factories create objects; proxies support transactions and AOP; template APIs simplify repetitive infrastructure work; application events notify in-process listeners; and filter/interceptor chains apply ordered cross-cutting behavior. These are pattern similarities or framework implementations, not a requirement to wrap every Spring component in a hand-built GoF class.

Prefer composition when behavior must be mixed and tested independently. Strategy, Command, and state-specific handlers can improve unit testing because behavior is isolated behind small contracts. Validate the benefit against extra types, indirection, configuration, and runtime failure modes. Follow Open/Closed Principle where stable variation exists, but do not design for speculative future changes.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
