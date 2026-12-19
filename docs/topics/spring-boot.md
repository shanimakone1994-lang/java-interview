# Spring and Spring Boot

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 0. What is the difference between Spring MVC and Spring Boot?

Spring MVC is a web framework/module in the Spring Framework for building HTTP applications. It provides controllers, handler mappings, request/response conversion, validation, interceptors, exception handling, view resolution, and REST support. Spring MVC still requires application configuration and dependency setup.

Spring Boot is an opinionated application framework for rapidly creating and running Spring applications. It adds auto-configuration, starters, embedded servers, externalized configuration, Actuator, logging defaults, package/dependency conventions, and executable application packaging. It can include Spring MVC through `spring-boot-starter-web`.

| Area | Spring MVC | Spring Boot |
|---|---|---|
| Purpose | Build web applications and REST APIs | Bootstrap and operate Spring applications with conventions |
| Configuration | Usually explicit XML/Java configuration | External properties plus conditional auto-configuration |
| Server | Deployed to an external servlet container or configured in an application | Can run with an embedded Tomcat, Jetty, or Undertow server |
| Dependencies | Developers assemble Spring and servlet dependencies | Starters provide curated dependency sets |
| Production features | Provided by Spring or separately configured libraries | Actuator, metrics, health, graceful shutdown, and logging defaults are integrated |
| Typical relationship | A web framework used inside the Spring ecosystem | A runner and configuration layer built on Spring and can use Spring MVC |

```java
// Spring MVC controller: request handling belongs to Spring MVC.
@RestController
@RequestMapping("/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @GetMapping("/{id}")
    public OrderResponse get(@PathVariable long id) {
        return orderService.findById(id);
    }
}

// Spring Boot entry point: Boots the application and enables component scanning,
// auto-configuration, and the embedded server when the web starter is present.
@SpringBootApplication
public class OrderApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }
}
```

**Interview example:** Spring MVC answers “How should HTTP requests be routed and handled?” Spring Boot answers “How should the Spring application be assembled, configured, started, and operated?” They are not mutually exclusive: a Spring Boot REST application commonly uses Spring MVC. Spring Boot does not replace the Spring Framework or Spring MVC; it simplifies its setup and runtime.

## 1. What is dependency injection?

Dependency injection supplies a component's collaborators rather than having the component construct them directly. It improves testability and allows configuration by abstraction.

## 2. What is an inversion-of-control container?

Spring's `ApplicationContext` creates, configures, wires, and manages beans according to metadata.

## 3. Which constructor injection is preferred?

Constructor injection makes required dependencies explicit and supports immutable fields. It also fails fast when the context cannot assemble an object.

## 4. What is a bean lifecycle?

It includes instantiation, population, bean post-processing, initialization callbacks, use, and destruction.

## 5. What is `@SpringBootApplication`?

It combines configuration, component scanning, and enablement of auto-configuration.

## 6. How does auto-configuration work?

Spring Boot detects classpath dependencies and properties, then conditionally creates default beans. Explicit user configuration can override defaults.

## 7. What is a proxy used for?

A proxy can add behavior around a bean, such as transactions, security, caching, or metrics. It also introduces potential self-invocation and class-design constraints.

## 8. Why does `@Transactional` sometimes fail within the same bean?

A self-call bypasses the proxy, so transaction advice is not applied. Move the transaction boundary to a separate bean or use a supported framework mechanism instead of relying on self-invocation.

## 9. How does Spring resolve multiple beans of one type?

Use `@Primary`, `@Qualifier`, injected collections/maps, or a strategy interface that allows runtime selection.

## 10. What is `@ConfigurationProperties` useful for?

It binds external configuration to typed objects and supports validation. It is preferable to scattering `@Value` lookups throughout application code.

## 11. What is Spring Boot actuator used for?

It exposes operational endpoints for health, metrics, environment, and diagnostics. Production deployments must secure sensitive endpoints and avoid leaking secrets.

## 12. How do Spring profiles affect configuration?

Profiles activate environment-specific beans or property sources. Use profiles for configuration differences, not broad application branches.

## Experienced-level Spring Boot interview questions

### 13. How do you investigate a slow or failing application startup?

Separate bean creation from external I/O, inspect startup logs and condition-evaluation diagnostics, and identify expensive initialization, component-scan breadth, migrations, remote calls, and eager clients. Measure startup phases before optimizing. Move nonessential work to an explicit readiness-aware background process rather than hiding failures; required configuration and dependencies should still fail clearly.

### 14. How do you design configuration across environments?

Keep defaults in application configuration, inject environment-specific values externally, bind related settings with validated `@ConfigurationProperties`, and protect secrets with a secret manager. Define precedence and avoid profile-specific business logic. Validate required values at startup and document which settings can change without restart.

### 15. What is the difference between readiness and liveness?

Readiness says whether an instance should receive traffic; liveness says whether restarting the process is a reasonable recovery action. A transient downstream outage should not automatically fail liveness and cause a restart storm. Include only dependencies whose absence means the instance cannot serve its intended traffic in readiness policy, and set probe timeouts and thresholds from observed startup and recovery behavior.

### 16. How do you diagnose an auto-configuration conflict?

Inspect the condition evaluation report, active profiles, classpath, properties, and bean candidates. Determine which conditional configuration matched and why, then prefer an explicit, narrow override or property change. Exclude an auto-configuration only when you understand the beans and behavior it supplied; avoid broad component scans and multiple competing starters.

### 17. How do you make a Spring Boot service graceful during shutdown?

Stop accepting new work, allow in-flight requests to finish within a bounded grace period, stop consumers and schedulers, then close pools and clients in dependency order. Coordinate the framework shutdown timeout with container termination grace periods and load-balancer draining. Test shutdown under active requests and message processing, including what happens when the grace period expires.

### 18. How should a singleton bean handle concurrent requests?

Singleton means one bean instance per application context, not one request at a time. Keep services stateless where possible; use immutable dependencies and store request state in method-local variables. If shared mutable state is required, define its synchronization, atomicity, and lifecycle explicitly, while considering a concurrent data structure or external store.

### 19. How do you manage background jobs and scheduled work?

Use bounded executors, explicit concurrency and rejection policies, timeouts, observability, and a shutdown strategy. For scheduled jobs, consider whether multiple application replicas may run the same job; use a distributed coordination or idempotent-work design when duplicates are not acceptable. Do not rely on an in-memory scheduler for durable job delivery.

### 20. How do you diagnose memory or thread growth in production?

Correlate heap, allocation, GC pause, live-thread, queue-depth, and request metrics over time. Capture heap or thread diagnostics safely, inspect retaining paths and blocked/waiting work, and distinguish a leak from legitimate load or unbounded queues. Reproduce with representative traffic, set resource bounds, and verify that the fix changes the trend rather than only increasing limits.

### 21. How do you structure API error handling?

Use centralized exception translation for stable error shapes and status codes, but preserve domain-specific semantics. Distinguish validation, not-found, conflict, dependency, and unexpected failures; include a correlation ID without exposing stack traces or secrets. Log unexpected failures once at an appropriate boundary and keep internal diagnostics separate from client responses.

### 22. How do you test auto-configuration and application wiring?

Use focused slice tests for MVC or persistence behavior, unit tests for plain business logic, and a small number of full-context tests for critical wiring. For reusable starters, test property binding, conditional bean presence/absence, and user overrides. Use realistic external dependencies for integration tests when behavior depends on a database, broker, or web server; do not mock away the behavior under test.

### 23. How do you reduce Spring Boot test startup time without weakening confidence?

Prefer unit and slice tests for most cases, reuse context configuration when appropriate, and avoid unnecessary component scanning and external services. Use test doubles only at clear boundaries and retain integration tests for framework wiring and infrastructure semantics. A faster suite is useful only if it still catches the failures the team relies on it to detect.

### 24. How do you introduce a cross-cutting feature safely?

Choose the narrowest mechanism that fits: a filter/interceptor for HTTP concerns, an AOP aspect for method-level policy, or an explicit application service for business behavior. Define ordering, error behavior, observability, and bypass cases. Test the interaction with transactions and security, and avoid invisible aspects that make control flow difficult to follow.

### Frequently asked senior interview questions

### 25. What is the difference between `REQUIRED` and `REQUIRES_NEW` transaction propagation?

`REQUIRED` joins the caller's transaction or creates one if none exists. `REQUIRES_NEW` suspends the caller's transaction and starts an independent one, so it can commit even if the outer transaction later rolls back. Use it deliberately: it consumes another connection and can create surprising partial success.

### 26. Which exceptions trigger rollback by default?

Spring's default transaction rules roll back on unchecked exceptions and `Error`, but not checked exceptions. Configure rollback rules when checked failures must roll back, and avoid swallowing exceptions if the transaction should fail. Verify the behavior at the actual proxied transaction boundary.

### 27. How do you resolve a circular dependency between Spring beans?

First split responsibilities or invert the dependency so the object graph becomes acyclic. A provider or lazy lookup can defer resolution when the relationship is genuinely indirect, but it should not conceal a design problem. Constructor cycles fail during context creation and are a useful architectural signal.

### 28. Why might `@Async` appear not to work?

Async execution requires async support and a call through the Spring proxy; a same-bean call bypasses the proxy. Use a configured, bounded executor and handle failures from `Future`/`CompletableFuture` or an async exception handler. Do not assume thread-local request, security, or transaction context is automatically propagated.

### 29. What is the difference between a servlet filter, a Spring MVC interceptor, and an AOP aspect?

A filter wraps servlet-level request and response processing, an interceptor runs around MVC handler execution, and an aspect advises matching Spring bean method calls. Choose based on the boundary: filters suit protocol-wide concerns, interceptors suit handler metadata, and aspects suit method-level cross-cutting behavior. None should replace authorization at the appropriate resource boundary.

### 30. How do you validate incoming REST requests?

Use Bean Validation constraints on request DTOs and trigger validation at the controller boundary, then translate violations into a consistent client error response. Keep transport validation separate from domain invariants, which must also be enforced when the domain is invoked outside HTTP. Avoid returning internal exception details.

### 31. How do you choose between `RestClient` and `WebClient` for outbound HTTP?

Use `RestClient` for a straightforward synchronous request/response flow. Use `WebClient` when reactive composition or non-blocking streaming is needed, and avoid blocking calls in a reactive pipeline. Choose based on the application's execution model, then configure timeouts, connection pooling, error mapping, and metrics explicitly.

### 32. How do retries and circuit breakers work together?

Retries can help with transient failures, while a circuit breaker stops repeated calls to a failing dependency. Bound retries, use backoff and jitter, and retry only operations that are safe to repeat; coordinate retry budgets across layers to avoid multiplying load. Provide a deliberate fallback and monitor both dependency health and fallback use.

### 33. What makes caching difficult in a Spring application?

Cache correctness depends on stable keys, clear expiration and invalidation rules, and consistency with writes. `@Cacheable` is proxy-based, so self-invocation may bypass it; cache entries may also become stale across application instances. Decide explicitly whether the cache is local or shared and measure hit rate, memory, and stale-data impact.

### 34. How do you find and fix an N+1 database query problem?

Inspect generated SQL and query counts under representative data, then use an intentional fetch plan, projection, or batch strategy. Avoid globally eager relationships as a blanket fix because they can over-fetch and create large joins. Keep pagination and transaction boundaries in mind, and verify query count and response size in a regression test.

### 35. How do you create reliable integration tests for database-backed services?

Test against the same database engine and meaningful schema behavior used in production when practical; ephemeral containers are one option. Apply migrations, isolate test data, and verify transaction and constraint behavior instead of mocking the repository. Keep tests deterministic and clean up resources even when assertions fail.

### 36. How would you build a reusable Spring Boot starter?

Package focused auto-configuration separately from the starter dependency bundle. Make configuration conditional on classpath and properties, use `@ConditionalOnMissingBean` to let applications override defaults, and bind settings through validated `@ConfigurationProperties`. Test activation, back-off, and property behavior in a consuming application context.

### 37. How do you configure multiple Spring Boot server instances?

Normally, one Spring Boot application context starts one embedded web server. For multiple instances, run the same application artifact more than once and assign each instance a distinct port, for example with `server.port` in external configuration or `SERVER_PORT` in the environment. Put a reverse proxy or load balancer in front of the instances; in production, deployment platforms commonly manage replicas and routing. Keep instances stateless where possible, externalize shared state such as sessions and files, and make scheduled jobs and message consumers safe when they run in more than one replica. For local testing, start separate processes with different ports. Avoid trying to start a second embedded server by declaring another server factory in the same application context unless there is a specific, well-understood requirement.

### 38. How do you configure multiple databases in Spring Boot?

Give each database its own connection properties and `DataSource` bean. For JDBC, create a qualified `JdbcTemplate` per data source. For JPA, also create a separate `EntityManagerFactory` and `PlatformTransactionManager` for each database, and map each `@EnableJpaRepositories` to its repository package and matching factory/transaction manager. Mark one set `@Primary` if Spring needs a default, and use `@Qualifier` when injecting a specific one. For example, use separate property prefixes such as `app.datasource.orders` and `app.datasource.reporting`; do not put credentials in source control. Configure migrations separately for each database and verify each repository uses the intended database. Local transactions do not make a write across both databases atomic; use an outbox/saga pattern or deliberately configure distributed transactions when cross-database atomicity is a real requirement.

## Common Spring Boot annotations (quick reference)

| Annotation | Typical use |
|---|---|
| `@SpringBootApplication` | Main application class; combines configuration, auto-configuration, and component scanning. |
| `@Component` | Register a general-purpose class as a Spring bean. |
| `@Service` | Mark application/service-layer logic as a bean. |
| `@Repository` | Mark persistence-layer logic; also enables persistence exception translation. |
| `@Configuration` | Declare a class containing bean definitions. |
| `@Bean` | Register a method's return value as a Spring-managed bean. |
| `@Autowired` | Request dependency injection; usually unnecessary on a class's single constructor. |
| `@Qualifier` / `@Primary` | Select a particular bean when multiple candidates exist. |
| `@Value` | Inject a property or resource value; use `@ConfigurationProperties` for grouped, typed settings. |
| `@Profile` | Activate a bean or configuration only for selected profiles. |
| `@ConfigurationProperties` | Bind a property prefix to a typed, validated configuration object. |
| `@EnableConfigurationProperties` | Register and enable a `@ConfigurationProperties` type. |
| `@RestController` | Declare HTTP handlers whose return values are written to the response body. |
| `@RequestMapping` | Set a shared or specific HTTP path and request conditions. |
| `@GetMapping` / `@PostMapping` | Map GET or POST requests to handler methods. |
| `@PathVariable` | Bind a path segment, such as `/users/{id}`, to a method parameter. |
| `@RequestParam` | Bind a query parameter, such as `?page=2`, to a method parameter. |
| `@RequestBody` | Deserialize the request body, commonly JSON, into a Java object. |
| `@Valid` | Trigger Bean Validation for a request or method parameter. |
| `@Transactional` | Define a transaction boundary on a proxied method or class; self-invocation bypasses proxy advice. |
| `@ControllerAdvice` / `@RestControllerAdvice` | Centralize exception or response handling for MVC and REST controllers. |
| `@ExceptionHandler` | Map one or more exception types to a response inside advice or a controller. |
| `@EnableScheduling` | Enable Spring's scheduled-task infrastructure. |
| `@Scheduled` | Run fixed-delay, fixed-rate, cron, or initial-delay scheduled work. |
| `@EnableAsync` / `@Async` | Enable and invoke a method asynchronously on a configured executor. |
| `@EnableCaching` / `@Cacheable` | Enable the cache abstraction and return cached values. |
| `@CachePut` / `@CacheEvict` | Update or remove cache entries after or around method execution. |
| `@EventListener` | Handle an application event synchronously or according to listener configuration. |
| `@TransactionalEventListener` | Run event logic after commit, rollback, or completion of a transaction. |
| `@ConditionalOnProperty` | Register configuration only for matching property values. |
| `@ConditionalOnClass` / `@ConditionalOnMissingBean` | Add starter/default behavior only when classpath or existing beans satisfy conditions. |
| `@Import` | Import additional configuration classes, selectors, or registrar behavior. |
| `@Lazy` | Defer a singleton's creation or proxy resolution until needed. |

Constructor parameters are injected automatically when a class has one constructor, so prefer constructor injection and omit `@Autowired` in that case. The Spring AI example applies these basics in [the RAG project guide](spring-ai-rag.md).

## Spring Security filter chain at a glance

An incoming request is matched to a configured `SecurityFilterChain`; filters can load or establish the security context, authenticate credentials (for example, a bearer token), apply authorization rules, and translate authentication or access-denied failures before the request reaches the controller. Exact filters and order depend on configuration. Keep authorization checks at the service/resource boundary too, and never treat a gateway-only check as sufficient for a service that can be reached through another path.

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

**Follow-up:** How would you test a Spring service that uses a repository and transaction boundary?
