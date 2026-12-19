# 18. OOP & SOLID

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. What is SRP and how apply it?
The Single Responsibility Principle means a class or module should have one main reason to change. Responsibilities are usually grouped around a business capability or stable collaborator rather than around arbitrary code size. Applying SRP means separating persistence, validation, presentation, orchestration, and reporting when those concerns evolve independently. The goal is not one method per class but cohesive units whose changes are understandable and limited.

**Mechanism / example:** Split `UserService` into registration use-case logic, a password validator, a repository, and an email notifier.

**Depth:** Junior: explain one responsibility. Middle: refactor mixed classes. Senior: align modules with ownership and change rates.

**Pitfalls / follow-up:** A “one responsibility” claim should identify the reason to change, not merely count methods or classes.

## 2. SRP violation example
A `UserService` that validates input, queries the database, hashes passwords, sends emails, and generates audit reports has several reasons to change. A change in password policy, persistence, notification format, or reporting can affect the same large class and make tests brittle. The mixed responsibilities also increase the chance that one modification accidentally changes unrelated behavior. Extracting role-specific collaborators reduces coupling and makes code ownership clearer.

**Mechanism / trade-off:** Keep the use case class as an orchestrator, while repositories, validators, and notification clients own their infrastructure details.

**Depth:** Junior: identify mixed concerns. Middle: propose extraction boundaries. Senior: evaluate distributed module ownership and transaction boundaries.

**Pitfalls / follow-up:** Do not extract every dependency into tiny classes if the resulting orchestration is harder to understand.

## 3. Open/Closed Principle
The Open/Closed Principle states that modules should be open for extension but closed for changes to stable behavior. A caller should be able to add behavior through an implementation or configuration without modifying existing branching logic. Interfaces, strategies, plugins, and polymorphism are common mechanisms. The principle is especially valuable in frequently changing policy areas, but it should not lead to speculative abstractions.

**Mechanism / example:** `PaymentProcessor` implementations can add Card, Wallet, or Bank strategies without changing the order service.

**Depth:** Junior: define extension point. Middle: replace type switches. Senior: balance plugin cost and domain stability.

**Pitfalls / follow-up:** Overcreating interfaces for every tiny class can reduce clarity and provide no real extension need.

## 4. Refactor OCP violation
An OCP violation occurs when adding a supported type requires editing a central switch or `if` chain. Refactoring begins by identifying the invariant operation and extracting it into an interface or abstract behavior. Each concrete type implements the operation, and the caller depends only on the abstraction. The implementation registry or dependency-injection container becomes the extension point.

**Mechanism / trade-off:** A `PricingStrategy` interface can replace `if retail/partner/vip` logic. Adding a strategy does not change the total calculation method.

**Depth:** Junior: introduce interface. Middle: test polymorphism. Senior: manage plugin discovery and compatibility.

**Pitfalls / follow-up:** A switch that changes rarely may be simpler than a plugin framework; evaluate actual change frequency.

## 5. Liskov Substitution Principle
The Liskov Substitution Principle requires that a subtype remain behaviorally substitutable for its declared supertype. It is not enough to compile or inherit the same method names; preconditions, postconditions, invariants, and documented exceptions must remain compatible. A caller should not need special-case checks after receiving a subtype. Violations often appear as surprise behavior or weakened guarantees.

**Mechanism / example:** A `Rectangle` subtype must preserve width and height behavior expected by callers. A subclass that silently changes both dimensions violates substitution even if tests compile.

**Depth:** Junior: explain valid subclass replacement. Middle: identify stronger/weaker behavior. Senior: design contracts and hierarchy tests.

**Pitfalls / follow-up:** Adding stricter input rejection or changing observable side effects can be an LSP violation even without a type error.

## 6. LSP violation example
A common LSP violation is a `Square` subclass that extends `Rectangle` but overrides `setWidth` or `setHeight` to alter both dimensions. Code that sets width and then height on a `Rectangle` reference may not get the independent dimensions it expects, yet the type system sees no problem. The class has an is-a shape relationship but not a substitutable behavior contract. Composition or a distinct abstraction for dimension behavior is usually safer.

**Mechanism / trade-off:** Model immutable `Rectangle` and `Square` value types if independent mutation is not required. Otherwise avoid shared setters.

**Depth:** Junior: give square/rectangle example. Middle: explain contract behavior. Senior: use property tests or specification tests.

**Pitfalls / follow-up:** A subclass is invalid even if it passes a few happy-path tests if it violates caller assumptions.

## 7. Interface Seggregation Principle
The Interface Segregation Principle advises against broad interfaces that force clients to implement unrelated operations. Small, role-specific interfaces let implementations depend only on behavior they really provide or consume. Segregation reduces compile-time coupling and makes mock and substitute creation easier. The right granularity is usually driven by the clients' capabilities, not by a data model.

**Mechanism / example:** Split `Repository` into `UserReader` and `UserWriter` if a reporting class only reads.

**Depth:** Junior: narrow interfaces. Middle: split role contracts. Senior: balance interface count with system boundaries.

**Pitfalls / follow-up:** Excessive one-method interfaces for every implementation can become a granularity burden.

## 8. Dependency Inversion Principle
Dependency Inversion means high-level policy should depend on abstractions, not on low-level implementation details. It separates domain decisions from database, network, and framework choices. The abstraction is owned or shaped by the high-level policy and implemented by infrastructure adapters. Dependency injection is a mechanism that supplies these abstractions at runtime, not the principle itself.

**Mechanism / trade-off:** An order use case depends on `PaymentGateway`, and the Stripe or mock implementation is injected. This improves testability and replacement.

**Depth:** Junior: depend on interface. Middle: apply ports/adapters. Senior: manage ownership and stable dependency boundaries.

**Pitfalls / follow-up:** A thin interface mirroring every implementation detail is not truly inversion; it is a leaky abstraction.

## 9. Why SOLID?
SOLID provides principles for reducing coupling, clarifying responsibilities, and preserving stable behavior while systems evolve. SRP and ISP reduce unrelated dependencies, OCP and DIP support extension, and LSP protects substitutability. The principles improve testability because smaller abstractions can be replaced or composed. They are guides rather than a mandatory checklist, and the benefit must be compared with the complexity of the codebase.

**Mechanism / trade-off:** SOLID can reduce change blast radius but may add interfaces and indirection. The best design has the minimum structure that addresses likely change.

**Depth:** Junior: summarize benefits. Middle: refactor toward principles. Senior: measure maintainability and architecture fitness.

**Pitfalls / follow-up:** Mechanical SOLID compliance can create over-engineering, while ignoring it creates hidden coupling.

## 10. Composition vs inheritance
Inheritance expresses an is-a relationship and reuses behavior from a base type. Composition expresses that an object has or delegates work to another collaborator, often making dependencies replaceable. Composition is generally safer for feature reuse because it avoids deep hierarchies and inherited implementation surprises. Inheritance remains useful for true substitutable contracts and intentional polymorphism.

**Mechanism / example:** A `TextEditor` can compose a `SpellChecker` rather than inherit from it. A `SavingsAccount` can inherit an `Account` contract if the LSP and domain semantics hold.

**Depth:** Junior: is-a versus has-a. Middle: choose implementation. Senior: evaluate hierarchy evolution.

**Pitfalls / follow-up:** Composition can become delegation clutter if every behavior is wrapped without a cohesive domain concept.

## 11. When prefer composition
Composition is preferable when behavior should be selected at runtime, when implementations share abilities without a strong is-a relationship, or when a hierarchy would become deep. It is also useful when an object should retain a stable public interface while internal dependencies change. The trade-off is more explicit wiring and delegation. For small immutable utilities or framework integration, inheritance may still be simpler.

**Mechanism / trade-off:** Decorators and strategies use composition to add behavior incrementally. Multiple capabilities can be combined without a multiple-inheritance workaround.

**Depth:** Junior: prefer composition for reuse. Middle: implement strategy/decorator. Senior: apply composition in bounded contexts.

**Pitfalls / follow-up:** The composition target must remain cohesive and independent enough to justify replacement and testing.

## 12. Delegation
Delegation is the act of forwarding an operation to another object that owns the implementation. It avoids duplicating behavior and allows the receiving object to preserve a high-level API while changing implementation. Delegates can be dependencies, strategies, or adapters at an architectural boundary. It is a central mechanism of composition.

**Mechanism / example:** `ReportService.generate()` delegates format-specific work to `PdfRenderer` or `CsvRenderer`.

**Depth:** Junior: explain forwarding. Middle: inject a delegate. Senior: ensure delegation contracts remain stable.

**Pitfalls / follow-up:** Excessive pass-through methods can signal that the wrapper has no meaningful responsibility.

## 13. SRP and cohesion
Single responsibility and cohesion both aim to keep closely related behavior together. High cohesion means an object's methods and state support the same purpose, while SRP identifies the number of reasons for change. The concepts overlap but are not identical: a cohesive class can still mix two independently changing responsibilities. Measuring responsibilities and change scenarios is more useful than mechanically counting methods.

**Mechanism / trade-off:** `InvoiceService` methods for draft, issue, and cancellation are cohesive if they belong to the invoice lifecycle, even though calculations and persistence are separate concerns.

**Depth:** Junior: relate responsibility and cohesion. Middle: identify hidden reasons to change. Senior: combine domain and team ownership analysis.

**Pitfalls / follow-up:** Do not split by technical keyword alone; validation and registration may belong in separate layers or one use case depending on context.

## 14. Multiple reasons to change
A class with multiple reasons to change couples unrelated stakeholders and technical concerns. For example, database format, notification policy, and reporting presentation may evolve independently. One stakeholder change can trigger a broad test, review, or deployment risk. Splitting responsibilities helps isolate change and ownership, but boundaries should reflect real business or infrastructure evolution.

**Mechanism / trade-off:** Extract collaborators behind interfaces but keep the use case that coordinates them. This reduces implementation coupling without creating an anemic domain.

**Depth:** Junior: identify change reasons. Middle: extract responsibilities. Senior: align components with bounded contexts.

**Pitfalls / follow-up:** Avoid splitting merely because two methods are currently in the same file.

## 15. SOLID and testing
SOLID principles improve testability through narrow interfaces, replaceable implementations, and cohesive responsibilities. A class with one responsibility is easier to construct and verify in isolation. Dependency inversion lets tests replace databases or gateways with controlled doubles. However, testable code should also expose clear behavior and not merely add abstractions for the sake of test frameworks.

**Mechanism / trade-off:** Constructor-injected `Clock` and `PaymentGateway` enable deterministic tests. An interface should represent a meaningful business capability.

**Depth:** Junior: unit test one responsibility. Middle: mock dependencies. Senior: test contracts and integration boundaries.

**Pitfalls / follow-up:** Excessive interaction assertions can couple tests to implementation rather than observable behavior.

## 16. DIP and DI
Dependency inversion is an architectural principle: high-level policy depends on abstraction. Dependency injection is one mechanism for supplying those abstractions into a class at construction or method time. Spring and other containers automate dependency wiring, but DI can also be manual. The principles are related but independent; DIP can be applied through interfaces without a framework.

**Mechanism / example:** Constructor parameters for `Clock`, `Repository`, and `Notifer` are injected by the container or test setup.

**Depth:** Junior: distinguish concept and mechanism. Middle: use constructor injection. Senior: manage composition roots and adapters.

**Pitfalls / follow-up:** Adding `@Autowired` field injection does not prove DIP, and a container is not a substitute for architecture.

## 17. Law of Demeter
The Law of Demeter recommends that an object call methods on itself, its own fields, method parameters, directly created objects, or well-defined collaborators, rather than traversing deep object graphs. It reduces coupling to internal structure and makes API changes safer. The principle is especially useful for preventing `order.getCustomer().getAddress().getZipCode()` chains. A domain method or dedicated accessor may better preserve invariants.

**Mechanism / trade-off:** `order.shippingPostalCode()` hides address traversal and exposes a cohesive operation.

**Depth:** Junior: avoid long chains. Middle: create domain methods. Senior: evaluate distributed DTO navigation.

**Pitfalls / follow-up:** Blindly adding wrappers for every chain can cause feature envy or lose useful data-flow clarity.

## 18. Refactor a God Object
Refactoring a God Object starts by identifying responsibility clusters and domain invariants. Extract cohesive services or value objects, then move persistence and presentation concerns behind their own boundaries. Introduce interfaces only where behavior is intentionally replaceable. The refactor should be incremental and protected by tests to avoid moving every issue at once.

**Mechanism / trade-off:** Split a `PlatformManager` into use cases such as `UserRegistration`, `Billing`, and `AuditService`, while preserving an application facade if needed.

**Depth:** Junior: extract one class. Middle: introduce services. Senior: define bounded contexts and migration plans.

**Pitfalls / follow-up:** Moving methods between classes without changing responsibility merely recreates a distributed God Object.

## 19. SOLID for feature extension
SOLID supports feature extension by keeping stable policy separated from replaceable implementations. New payment methods, pricing rules, or notification channels can be added through interfaces and strategies instead of modifying established branches. Tests can verify the base behavior and each extension independently. The extension mechanism should be visible in the domain rather than hidden behind reflection or generic configuration.

**Mechanism / example:** Register a new `ShippingCalculator` implementation in the composition root or framework.

**Depth:** Junior: add implementations. Middle: use DI and contracts. Senior: version plugins and preserve compatibility.

**Pitfalls / follow-up:** Adding every potential feature as a strategy is speculation unless the change is likely or already requested.

## 20. Can all SOLID be followed simultaneously?
SOLID principles can complement one another, but following all mechanically can create unnecessary abstractions. Real designs require trade-offs among SRP, cohesion, extension cost, and readability. The principles are best used to explain why a design is painful or where change is likely. A small stable class may intentionally remain concrete rather than gain a speculative interface.

**Mechanism / trade-off:** A data record is naturally cohesive and does not need a service interface. A pricing policy with many variants often benefits from OCP.

**Depth:** Junior: principles are guidelines. Middle: justify trade-offs. Senior: validate architecture with change scenarios.

**Pitfalls / follow-up:** Ignoring SOLID to avoid small abstractions can make a single change affect many unrelated modules.

## 21. Determine single responsibility
Determine responsibility by listing the stakeholders or causes that might require a change. A class that serves unrelated audiences, such as users and administrators, may need separate use cases even if both manipulate the same data. It can also be split according to business invariants or technical lifecycles. The final boundary should optimize cohesion and explicit change isolation, not simply line count.

**Mechanism / trade-off:** `AccountService` may own registration, authentication, and profile updates as one account context, or they may be separate use cases at a larger scale.

**Depth:** Junior: ask why change. Middle: separate reasons. Senior: align with bounded contexts and teams.

**Pitfalls / follow-up:** Treating every technical operation as a reason to change can lead to micro-objects with no domain meaning.

## 22. SOLID anti-patterns
Common anti-patterns include God Objects, wide interfaces, switch-driven polymorphism in the wrong place, concrete high-level dependencies, and deep inheritance hierarchies that override behavior unexpectedly. These patterns increase change risk and make testing difficult. Refactoring begins with a clear contract and responsibility boundary rather than a blanket rewrite. Automated checks and code review can prevent local violations from becoming architecture-wide.

**Mechanism / example:** Replace a 30-method interface with role interfaces and inject only the required port.

**Depth:** Junior: recognize anti-patterns. Middle: refactor boundaries. Senior: create architecture tests and ownership rules.

**Pitfalls / follow-up:** A SOLID anti-pattern is a symptom, not the diagnosis; identify the actual coupling or change pressure first.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
