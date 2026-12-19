# Exceptions and Error Handling

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. What separates an `Error` from an `Exception`?

`Error` indicates serious JVM or system problems that applications normally do not catch. `Exception` represents conditions application code may handle or recover from.

## 2. What is the difference between checked and unchecked exceptions?

Checked exceptions extend `Exception` and must be handled or declared. Unchecked exceptions extend `RuntimeException` and can represent violations of API contracts or state assumptions.

## 3. How does try-with-resources work?

It closes `AutoCloseable` resources in reverse acquisition order after the try block, even during an exception.

```java
try (var input = new java.io.FileInputStream("data.bin")) {
    input.read();
}
```

## 4. Can multiple exceptions be handled together?

Yes, with multi-catch when the alternatives are unrelated in the exception hierarchy.

```java
try {
    read();
} catch (java.io.IOException | java.sql.SQLException ex) {
    throw new IllegalStateException("Read failed", ex);
}
```

## 5. Is `finally` always executed?

The `finally` block executes for normal and exceptional completion, but JVM shutdown, thread termination, or a fatal JVM failure can prevent it. It should not be used to swallow exceptions.

## 6. What are suppressed exceptions?

When try-with-resources closes resources after another exception, close failures are attached as suppressed exceptions rather than replacing the primary failure.

## 7. Why should exceptions not be used for expected branching?

Exception construction and stack unwinding are comparatively expensive. Validation and optional-return patterns are better for expected empty or invalid values.

## 8. How should a service translate exceptions?

Use domain exceptions internally and an API error boundary externally. Preserve a safe message and correlation ID; do not expose credentials or database details.

## 9. When should a custom exception be unchecked?

Use unchecked exceptions for caller programming violations or domain failures that cannot be meaningfully recovered by most callers. Prefer checked exceptions only when recovery is realistic and explicit.

## 10. What is exception chaining?

Wrap a low-level exception as the cause of a domain or API exception. This keeps useful diagnosis while presenting a coherent abstraction.

**Follow-up:** How would you design retry-safe exception handling for a payment request?

## 11. How do you create a custom exception?

Create custom exceptions for domain or application conditions that deserve a stable business meaning. A custom exception should usually extend `RuntimeException` when callers cannot recover through a checked-exception contract and the failure is a normal application outcome.

```java
public class ResourceNotFoundException extends RuntimeException {
    private final String resource;
    private final String id;

    public ResourceNotFoundException(String resource, String id) {
        super(resource + " with id '" + id + "' was not found");
        this.resource = resource;
        this.id = id;
    }

    public String getResource() {
        return resource;
    }

    public String getId() {
        return id;
    }
}

public class ResourceConflictException extends RuntimeException {
    public ResourceConflictException(String message) {
        super(message);
    }

    public ResourceConflictException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

A custom exception can carry a machine-readable code or domain fields. Avoid embedding HTTP status codes in the service/domain exception; the HTTP layer should decide how to expose the service result to REST clients.

```java
@Service
public class CustomerService {

    private final CustomerRepository repository;

    public CustomerService(CustomerRepository repository) {
        this.repository = repository;
    }

    public Customer findById(String id) {
        return repository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Customer", id));
    }

    public Customer create(Customer customer) {
        if (repository.existsByEmail(customer.email())) {
            throw new ResourceConflictException(
                "A customer with this email already exists"
            );
        }
        return repository.save(customer);
    }
}
```

## 12. How do you handle custom exceptions globally?

Use `@RestControllerAdvice` and `@ExceptionHandler` to translate exceptions at the API boundary. Keep the response shape consistent and include a correlation ID when the application uses request tracing.

```java
public record ApiError(
    String code,
    String message,
    Instant timestamp,
    String path,
    Map<String, String> fieldErrors
) {}
```

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ApiError> handleNotFound(
            ResourceNotFoundException ex,
            HttpServletRequest request) {

        ApiError body = new ApiError(
            "RESOURCE_NOT_FOUND",
            ex.getMessage(),
            Instant.now(),
            request.getRequestURI(),
            Map.of()
        );

        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(body);
    }

    @ExceptionHandler(ResourceConflictException.class)
    public ResponseEntity<ApiError> handleConflict(
            ResourceConflictException ex,
            HttpServletRequest request) {

        ApiError body = new ApiError(
            "RESOURCE_CONFLICT",
            ex.getMessage(),
            Instant.now(),
            request.getRequestURI(),
            Map.of()
        );

        return ResponseEntity.status(HttpStatus.CONFLICT).body(body);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiError> handleValidation(
            MethodArgumentNotValidException ex,
            HttpServletRequest request) {

        Map<String, String> fieldErrors = ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .collect(Collectors.toMap(
                FieldError::getField,
                error -> Optional.ofNullable(error.getDefaultMessage())
                    .orElse("Invalid value"),
                (first, second) -> first
            ));

        ApiError body = new ApiError(
            "VALIDATION_FAILED",
            "One or more fields are invalid",
            Instant.now(),
            request.getRequestURI(),
            fieldErrors
        );

        return ResponseEntity.badRequest().body(body);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiError> handleUnexpected(
            Exception ex,
            HttpServletRequest request) {

        // Log the full exception and correlation trace ID here.
        ApiError body = new ApiError(
            "INTERNAL_ERROR",
            "An unexpected error occurred",
            Instant.now(),
            request.getRequestURI(),
            Map.of()
        );

        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(body);
    }
}
```

The last handler should not expose database messages, SQL, credentials, stack traces, or internal host names. Log the original exception once at an appropriate application boundary and return a safe, stable client message.

### Controller example

```java
@RestController
@RequestMapping("/customers")
public class CustomerController {

    private final CustomerService customerService;

    public CustomerController(CustomerService customerService) {
        this.customerService = customerService;
    }

    @GetMapping("/{id}")
    public Customer get(@PathVariable String id) {
        return customerService.findById(id);
    }

    @PostMapping
    public ResponseEntity<Customer> create(
            @Valid @RequestBody CustomerRequest request) {

        Customer customer = customerService.create(request.toCustomer());
        return ResponseEntity.status(HttpStatus.CREATED).body(customer);
    }
}
```

### Checked versus unchecked custom exceptions

| Choice | Use it when | Example |
|---|---|---|
| Custom `RuntimeException` | A service/domain failure can propagate through an application boundary | `CustomerNotFoundException` |
| Custom checked `Exception` | A caller can realistically recover and a compile-time contract is valuable | A legacy integration throws a recoverable import exception |
| `Optional<T>` | The absence is normal and does not need exception/winding overhead | Find an optional email preference |
| Framework exception | Spring already represents the condition accurately | `MethodArgumentNotValidException` |

**Production points:** handle known exceptions explicitly, log unexpected exceptions with a trace/correlation ID, keep domain exceptions separate from HTTP concerns, map validation separately, and avoid broad `catch (Exception)` blocks inside business services.

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
