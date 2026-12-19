# REST and HTTP

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. What makes an API REST-style?

It uses resource identifiers, standard HTTP semantics, representations, stateless interactions, and hypermedia when appropriate.

## 2. What is statelessness?

Each request carries the information required to process it. Server-side session state is not used as an implicit request dependency.

**Authentication trade-off:** A session cookie usually carries an opaque identifier while server-side state is stored in a session store; this supports straightforward revocation but requires shared state or affinity across instances. A signed JWT carries claims that each service can validate without a session lookup, but revocation, claim freshness, key rotation, and short expiry need explicit handling. Choose based on deployment and security requirements, not a blanket claim that JWT is always preferable.

## Resource identifiers and query parameters

Use a path variable such as `/users/{id}` to identify a resource. Use query parameters such as `/users?page=2&status=active` for filtering, searching, sorting, or pagination of a collection. Validate and bound query values; do not treat a query parameter as authorization merely because it selects a resource.

## Consistent errors and API versions

Centralized exception handling should translate known validation, not-found, conflict, and unexpected failures into stable status codes and a consistent error body. Include a correlation identifier, but do not expose stack traces or secrets. API versions can be expressed in a URI, header, or media type; choose one policy, preserve backward compatibility where possible, and document deprecation rather than assuming one style is universally preferred.

## 3. What is an idempotent method?

Repeating the operation produces the same server state. `PUT` and `DELETE` are normally idempotent; `POST` is not inherently idempotent.

## 4. What is the difference between `PUT` and `PATCH`?

`PUT` replaces the target resource representation. `PATCH` applies a partial modification and should document merge semantics.

## 5. When should 401 be used versus 403?

`401` means authentication is missing or invalid. `403` means the authenticated principal lacks permission for the operation.

## 6. How should REST endpoints be named?

Use nouns and resource hierarchies, for example `/orders/{id}/payments`. Use HTTP methods for operations and avoid action verbs in ordinary CRUD URLs.

## 7. What is content negotiation?

The client requests a representation using `Accept`, while `Content-Type` describes the representation sent in a request or response.

## 8. How should API failures be represented?

Use appropriate status codes and a stable error body containing a machine-readable code, human-readable message, correlation ID, and optionally validation details.

**Follow-up:** Design a retry contract for `POST /payments` to avoid duplicate charges.

## 9. What is the difference between Feign Client, `WebClient`, and `RestTemplate`?

All three make HTTP calls from a Spring application, but they offer different programming models and execution styles.

| Feature | Feign/OpenFeign Client | `WebClient` | `RestTemplate` |
|---|---|---|---|
| Programming model | Declarative interface with annotations | Fluent reactive-style API | Imperative/template API |
| Execution style | Synchronous in the traditional Spring stack | Non-blocking and reactive; can also be used for blocking calls | Synchronous |
| Spring integration | Via Spring Cloud OpenFeign | Native Spring WebFlux API and Spring MVC compatible | Legacy Spring class; maintained for compatibility in modern Spring dependencies |
| Request/response | Declarative URL, method, headers, parameters, and encoders | Explicit fluent request builder | Explicit exchange or `getForObject`, `postForEntity`, and related methods |
| Best for | Stable service-to-service HTTP contracts, load balancing, and service discovery | Reactive applications or non-blocking HTTP composition | Existing applications and simple synchronous integrations |
| Main trade-off | Extra framework and configuration; hidden behavior needs observability | Reactive and backpressure concepts require care | Imperative API is simple, but new code commonly prefers `RestClient` or `WebClient` depending on runtime model |

### Spring MVC example with Feign

```java
@FeignClient(name = "customer-service", url = "${clients.customer-service.url}")
public interface CustomerClient {

    @GetMapping("/customers/{id}")
    CustomerResponse getCustomer(@PathVariable("id") String id);

    @PostMapping("/customers")
    CustomerResponse createCustomer(@RequestBody CustomerRequest request);
}
```

Enable declarative clients in Spring Cloud if your application uses OpenFeign:

```java
@EnableFeignClients
@SpringBootApplication
public class OrderApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }
}
```

Configure timeouts, retries, error decoding, authentication, load balancing, circuit breakers, and metrics explicitly. A Feign interface hides HTTP mechanics, so production failures can be harder to diagnose unless downstream status, latency, and errors are observable.

### `WebClient` example

```java
@Bean
WebClient customerWebClient(WebClient.Builder builder) {
    return builder
        .baseUrl("https://customer-service.example.com")
        .build();
}

@Service
public class CustomerGateway {

    private final WebClient webClient;

    public CustomerGateway(WebClient webClient) {
        this.webClient = webClient;
    }

    public Mono<CustomerResponse> getCustomer(String id) {
        return webClient.get()
            .uri("/customers/{id}", id)
            .accept(MediaType.APPLICATION_JSON)
            .retrieve()
            .onStatus(status -> status.is4xxClientError(), response ->
                Mono.error(new CustomerClientException("Customer request failed")))
            .bodyToMono(CustomerResponse.class);
    }
}
```

`WebClient` is the reactive Spring client. Do not call `.block()` inside a reactive pipeline, because it can defeat non-blocking execution and consume limited thread resources. A blocking application can use `RestClient` or another synchronous client instead of switching the whole application to reactive code only for HTTP calls.

### `RestTemplate` example

```java
@Service
public class LegacyCustomerGateway {

    private final RestTemplate restTemplate;

    public LegacyCustomerGateway(RestTemplate restTemplate) {
        this.restTemplate = restTemplate;
    }

    public CustomerResponse getCustomer(String id) {
        return restTemplate.getForObject(
            "/customers/{id}",
            CustomerResponse.class,
            id
        );
    }
}

@Bean
RestTemplate restTemplate(RestTemplateBuilder builder) {
    return builder
        .rootUri("https://customer-service.example.com")
        .connectTimeout(Duration.ofSeconds(2))
        .readTimeout(Duration.ofSeconds(3))
        .build();
}
```

`RestTemplate` is commonly used in existing Spring applications. For new synchronous code, teams often prefer Spring's `RestClient`, while `WebClient` is preferred for reactive code. Continue to configure connection limits, connect/read timeouts, retries, error mapping, authentication, and metrics regardless of the client.

### Interview recommendation

- Use Feign/OpenFeign when a declarative, annotated interface matches the service contract and Spring Cloud features are already present.
- Use `WebClient` for a reactive application or a non-blocking integration pipeline.
- Use `RestTemplate` mainly for existing code or straightforward compatibility needs.
- Use `RestClient` for new synchronous Spring applications in environments where it is available.
- Never retry every HTTP request: only retry safe, idempotent operations, with bounded attempts, backoff, and jitter.

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
