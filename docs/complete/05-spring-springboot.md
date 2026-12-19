# 05. Spring / Spring Boot

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. Dependency Injection
Dependency Injection gives a component its dependencies from outside rather than constructing all of them internally. It decouples policy from implementation and enables tests to supply controlled collaborators. Spring's IoC container resolves beans and wires them based on metadata. Constructor injection makes required dependencies explicit and fail-fast.
**Mechanism / trade-off:** High-level service depends on a repository interface; container supplies implementation.
**Depth:** Junior: supply dependencies. Middle: constructor. Senior: composition roots.
**Pitfalls / follow-up:** DI does not remove hidden static dependencies or mutable global state.

## 2. Constructor vs setter vs field injection
Constructor injection supplies required dependencies at creation and supports final fields. Setter injection supports optional or changing collaborators and can create partially initialized beans if used incorrectly. Field injection is concise but hides dependencies and makes isolated construction harder. Constructor injection is usually preferred for required services.
**Mechanism / example:** `class Service { final Repo repo; Service(Repo repo)... }`.
**Depth:** Junior: compare. Middle: testability. Senior: lifecycle and proxies.
**Pitfalls / follow-up:** Field injection plus reflection hides dependency cycles and API requirements.

## 3. Recommended injection
Constructor injection is recommended for required dependencies because it makes the contract explicit and ensures the object cannot be created without valid collaborators. It works well with final fields and unit tests. Optional dependencies can use setters or an optional bean lookup with clear semantics. Spring also supports it directly without reflection annotations.
**Mechanism / trade-off:** Constructor arguments define the composition root and required configuration.
**Depth:** Junior: constructor. Middle: immutable. Senior: circular dependencies.
**Pitfalls / follow-up:** Constructor cycles can reveal architectural coupling rather than need setter injection.

## 4. Bean
A Spring bean is an object managed in an `ApplicationContext` lifecycle. The container creates, configures, wires, initializes, and destroys it according to metadata. A bean can be a component, repository, service, controller, or explicit `@Bean`. Bean scope determines instance lifetime.
**Mechanism / example:** `@Component class InvoiceService` is discovered and registered.
**Depth:** Junior: managed object. Middle: lifecycle. Senior: scopes and proxies.
**Pitfalls / follow-up:** A bean's class need not implement Spring interfaces; annotations define metadata.

## 5. Create Bean
Use stereotype annotations such as `@Component`, `@Service`, `@Repository`, or `@Controller` for component discovery. Use `@Bean` methods in `@Configuration` for explicit construction, third-party objects, or factories. Conditional annotations can register beans only when classpath or properties match. Constructors or factory methods supply dependencies.
**Mechanism / trade-off:** Explicit `@Bean` gives control; stereotype discovery gives convention.
**Depth:** Junior: two methods. Middle: conditions. Senior: lifecycle.
**Pitfalls / follow-up:** Calling `@Bean` methods directly bypasses proxy behavior inside a configuration class.

## 6. Bean lifecycle
Spring instantiates a bean, injects dependencies, runs aware callbacks and BeanPostProcessors, executes initialization, exposes it for use, and eventually runs destruction. Initialization can include `@PostConstruct`, `InitializingBean`, or custom init methods. `BeanPostProcessor` can wrap or modify instances around initialization. Destruction depends on scope and context shutdown.
**Mechanism / trade-off:** Lifecycle hooks prepare and release resources; avoid heavy work in constructors.
**Depth:** Junior: stages. Middle: callbacks. Senior: AOP post-processing.
**Pitfalls / follow-up:** A bean that blocks initialization can delay application startup.

## 7. Lifecycle stages
The lifecycle includes constructor, dependency injection, awareness callbacks, BeanPostProcessor before-init, initialization, BeanPostProcessor after-init, use, and destruction. Some beans are proxied after post-processing. Scope creation can happen on lookup or first use. Destruction is guaranteed for managed singleton context shutdown under normal conditions.
**Mechanism / example:** `@PostConstruct` runs after dependencies are available.
**Depth:** Junior: stages. Middle: post-processors. Senior: proxies.
**Pitfalls / follow-up:** Constructor injection is safer than lifecycle-side field lookup.

## 8. BeanPostProcessor
A `BeanPostProcessor` receives bean instances before and after initialization and can modify or wrap them. Spring AOP proxies are commonly created through post-processing. It applies to all matching beans, so implementation must be efficient and avoid per-bean unsafe state. Post-processors are infrastructure-level hooks.
**Mechanism / trade-off:** Wrap a bean to add transactions or metrics; unwrap only through framework APIs.
**Depth:** Junior: modifies beans. Middle: init callbacks. Senior: proxy creation.
**Pitfalls / follow-up:** Incorrect processor logic can break bean identity or apply to itself recursively.

## 9. @PostConstruct/@PreDestroy
`@PostConstruct` runs after dependency injection and initialization callbacks, making it suitable for validation or startup registration. `@PreDestroy` runs before managed destruction and should release resources. The annotations are standard lifecycle callbacks. They should not perform unbounded network work or replace startup health management.
**Mechanism / trade-off:** Init hooks prepare state; destroy hooks clean resources.
**Depth:** Junior: annotation. Middle: lifecycle. Senior: startup failure.
**Pitfalls / follow-up:** Blocking init or destroy can delay application startup or shutdown.

## 10. Bean scope
Bean scope controls how many instances exist and how long they live. Singleton scope is one container instance, while prototype creates an instance for each lookup or injection. Web scopes bind instances to request, session, or application lifecycle. Proxy mode may be needed to inject a short-lived bean into a singleton.
**Mechanism / trade-off:** Singleton for stateless services; prototype for per-use state.
**Depth:** Junior: lifetime. Middle: request scope. Senior: proxies.
**Pitfalls / follow-up:** Injecting a request-scoped bean directly into a singleton can require a scoped proxy.

## 11. Spring scopes
Spring supports singleton and prototype core scopes plus request, session, application, websocket, or custom scopes in web environments. Singleton is default and should contain no mutable request state. Prototype creates a new instance for each container lookup or injection. Web scopes end with the HTTP or application lifecycle.
**Mechanism / example:** Request-scoped tracing context injected into a request controller.
**Depth:** Junior: name scopes. Middle: proxy. Senior: thread/context.
**Pitfalls / follow-up:** Singleton state can leak tenant or request data across calls.

## 12. Singleton vs prototype
A singleton bean is instantiated once per container and shared across injections. A prototype bean is created per lookup or injection and not automatically destroyed by the container. Singleton is suitable for stateless services, while prototype is suitable for explicit per-request mutable state. Prototype dependencies in a singleton require provider or lookup design.
**Mechanism / trade-off:** Prototype injection occurs once at singleton creation, so it does not create one instance per caller automatically.
**Depth:** Junior: count. Middle: proxy/provider. Senior: lifecycle.
**Pitfalls / follow-up:** Prototype scope does not provide thread safety or per-call state by itself.

## 13. Proxy
A Spring proxy is an object wrapper that intercepts calls and adds cross-cutting behavior such as transactions or caching. It can be JDK interface-based or CGLIB class-based depending on configuration. The proxy is usually injected into callers, not the original bean. Calls bypassing the proxy miss advice.
**Mechanism / trade-off:** JDK proxy follows interface; CGLIB subclasses class.
**Depth:** Junior: wrapper. Middle: self-invocation. Senior: proxy modes.
**Pitfalls / follow-up:** Proxies require public bean methods and can change `getClass` and final-method behavior.

## 14. When proxy created
Spring creates proxies for beans that need AOP features such as transactions, caching, security, or scoped targets. The proxy may be generated at bean initialization and wrapped around the original instance. It is not needed for every bean. Calls through the proxy receive advice, while internal self-calls do not.
**Mechanism / example:** `@Transactional` creates or participates in a proxy that begins and commits a transaction.
**Depth:** Junior: features. Middle: self-call. Senior: proxy mode.
**Pitfalls / follow-up:** Private methods and same-bean calls are not generally advised.

## 15. AOP
Aspect-Oriented Programming separates cross-cutting concerns from core business logic. Spring AOP uses runtime proxies and interceptors for supported join points, commonly method execution. It centralizes logging, security, transactions, and metrics. AOP advice is declarative and must remain understandable.
**Mechanism / trade-off:** Pointcuts select methods; advice wraps them around execution.
**Depth:** Junior: cross-cutting. Middle: proxies. Senior: limitations.
**Pitfalls / follow-up:** Excessive aspects make control flow and exception behavior hard to debug.

## 16. Aspect/advice/pointcut/join point
An aspect is a module containing cross-cutting behavior. Advice is the action before, after, around, or on exception. A pointcut selects join points, and a join point is a supported execution location. Spring examples include method interception. These concepts keep policy separate from business code.
**Mechanism / example:** A transaction advice pointcut selects `@Transactional` service methods.
**Depth:** Junior: definitions. Middle: around advice. Senior: weaving limits.
**Pitfalls / follow-up:** Broad pointcuts can intercept unexpected framework or library calls.

## 17. @Transactional
`@Transactional` begins a transaction at a service boundary and rolls it back or commits according to exception policy. It is usually implemented by proxy advice and can configure propagation, isolation, timeout, and read-only hints. It must be placed on an externally invoked bean method. The database and provider determine actual isolation behavior.
**Mechanism / trade-off:** Default runtime rollback; explicit checked rollback.
**Depth:** Junior: commit/rollback. Middle: propagation. Senior: self-invocation.
**Pitfalls / follow-up:** Catching a runtime exception without rethrowing can prevent rollback.

## 18. Transaction self-invocation
A same-bean method call bypasses a Spring proxy, so `@Transactional` advice may not run. This is a common Spring interview scenario. The fix is to move the transaction method to another bean or use an explicit transaction template. AspectJ weaving can change behavior but is not the default assumption.
**Mechanism / example:** `this.work()` bypasses proxy; `injectedService.work()` invokes advice.
**Depth:** Junior: same class. Middle: separate bean. Senior: proxy infrastructure.
**Pitfalls / follow-up:** Unit tests calling the bean directly can hide production proxy behavior.

## 19. Solve self-invocation
Move the transactional method into a separate bean or use `TransactionTemplate`/`TransactionManager` explicitly. This makes the transaction boundary visible and independent of proxy interception. An injected proxy or AopContext self-injection is a workaround but should be avoided unless framework constraints require it. Refactor responsibilities for cleaner design.
**Mechanism / trade-off:** External bean call creates a proxy boundary.
**Depth:** Junior: separate bean. Middle: template. Senior: framework policy.
**Pitfalls / follow-up:** AOPContext may be disabled and is more coupled than a service split.

## 20. Auto-configuration
Spring Boot auto-configuration conditionally creates beans based on classpath classes, properties, beans, and environments. It uses `@Conditional` annotations to provide defaults without preventing explicit configuration. Application beans can override many auto-configured defaults. Diagnostics explain why a condition matched or missed.
**Mechanism / example:** JDBC DataSource auto-config appears only when needed dependencies exist.
**Depth:** Junior: classpath. Middle: conditions. Senior: override and debugging.
**Pitfalls / follow-up:** Multiple starters can create competing configuration paths.

## 21. @SpringBootApplication
`@SpringBootApplication` combines `@Configuration`, `@EnableAutoConfiguration`, and `@ComponentScan`. It enables bean declaration, auto-configuration discovery, and package scanning from the main class package. It is normally placed on the application entry point. Scanning can be limited or expanded explicitly.
**Mechanism / trade-off:** It is a convenience annotation, not an application lifecycle API.
**Depth:** Junior: combine. Middle: packages. Senior: modular apps.
**Pitfalls / follow-up:** Components outside the package need explicit component scan configuration.

## 22. Starter
A Starter is a dependency bundle that brings libraries and default auto-configuration for a technology. It simplifies dependency management and Boot setup. It does not replace understanding the library or configuration. Starters may increase dependency and runtime footprint.
**Mechanism / example:** `spring-boot-starter-web` brings embedded server and MVC support.
**Depth:** Junior: dependency bundle. Middle: defaults. Senior: compatibility.
**Pitfalls / follow-up:** Adding multiple starters can bring conflicting libraries or versions.

## 23. @ComponentScan
`@ComponentScan` discovers stereotype beans in specified or default base packages. It excludes or includes classes by filters and uses application context metadata. Scanning can be broad or narrow for startup and modularity. It does not load beans from arbitrary JAR packages unless package paths match.
**Mechanism / trade-off:** Auto scanning is convenient; explicit base packages improve structure.
**Depth:** Junior: discovery. Middle: filters. Senior: modularity.
**Pitfalls / follow-up:** Scanning the repository root can increase startup and accidental components.

## 24. @Configuration class
A `@Configuration` class declares bean definitions and Spring proxy behavior for `@Bean` methods. It is processed into configuration metadata and supports conditional and profile logic. It should separate infrastructure construction from application methods. Configuration classes can import or register additional configuration.
**Mechanism / example:** `@Bean DataSource dataSource()` constructs a configured third-party object.
**Depth:** Junior: beans. Middle: proxy. Senior: modular config.
**Pitfalls / follow-up:** Calling bean methods directly can bypass lifecycle and singleton semantics.

## 25. Component stereotypes
`@Component` is generic, `@Service` marks service policy, `@Repository` is persistence and adds exception translation in supported stacks, and `@Controller` marks web handling. These stereotypes mainly add role and discovery semantics. The exact stereotype does not change basic bean scope. Use the most meaningful role.
**Mechanism / trade-off:** `@Controller` can use MVC infrastructure; `@RestController` combines response-body behavior.
**Depth:** Junior: names. Middle: roles. Senior: exception translation.
**Pitfalls / follow-up:** A stereotype name should reflect responsibility, not just be a replacement for `@Component`.

## 26. @Autowired
`@Autowired` asks Spring to inject a matching bean by type. It can be field, constructor, setter, or parameter based, and constructor injection is preferred. Missing or ambiguous candidates cause context startup failure. `@Qualifier` or `@Primary` resolves ambiguity.
**Mechanism / trade-off:** Constructor injection makes wiring explicit and testable.
**Depth:** Junior: by type. Middle: ambiguity. Senior: generics and qualifiers.
**Pitfalls / follow-up:** Field reflection injection is harder to test and can hide optional dependencies.

## 27. Multiple beans
When multiple beans implement a type, Spring needs selection through `@Primary`, `@Qualifier`, injected collection, or a strategy interface. `@Primary` sets default while qualifiers select named variants. Collections can select all candidates for ordered processing. The selection should reflect configuration not chance.
**Mechanism / example:** Inject `Map<String, PaymentProcessor>` and select by payment type.
**Depth:** Junior: primary/qualifier. Middle: collection. Senior: strategy.
**Pitfalls / follow-up:** `@Primary` can become hidden default behavior across modules.

## 28. @Qualifier
`@Qualifier` narrows autowiring to a named or custom-qualified bean candidate. It may accompany `@Autowired` or constructor parameters. Custom qualifier annotations can describe capabilities instead of implementation names. Qualifiers should avoid implementation-specific names when a role is the real contract.
**Mechanism / example:** `@Qualifier("stripe")` selects the Stripe implementation.
**Depth:** Junior: named bean. Middle: custom qualifier. Senior: configuration.
**Pitfalls / follow-up:** Qualifier strings become coupling if they don't represent a stable role.

## 29. Profiles
Profiles activate environment-specific beans or properties. They are commonly enabled by environment variables or system properties. Profiles can separate development, test, and production configuration but should not branch core business logic broadly. Typed configuration is usually safer for variations.
**Mechanism / trade-effect:** `@Profile("test")` registers a fake implementation only in test.
**Depth:** Junior: environment. Middle: property sources. Senior: modular deployment.
**Pitfalls / follow-up:** Profile branches can hide production code paths and increase configuration complexity.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
