# Spring and Spring Boot

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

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

## Spring Security filter chain at a glance

An incoming request is matched to a configured `SecurityFilterChain`; filters can load or establish the security context, authenticate credentials (for example, a bearer token), apply authorization rules, and translate authentication or access-denied failures before the request reaches the controller. Exact filters and order depend on configuration. Keep authorization checks at the service/resource boundary too, and never treat a gateway-only check as sufficient for a service that can be reached through another path.

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

**Follow-up:** How would you test a Spring service that uses a repository and transaction boundary?
