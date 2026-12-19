# Java 8, Java 17, and Java 21 Features

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

![Java 8, 17, and 21 feature roadmap](../../assets/diagrams/java-versions.svg)

Java versions can be understood as steps in how Java code is written and how applications handle concurrency. Java 8 introduced functional-style programming, Java 17 made modern data modeling and language features broadly available, and Java 21 made lightweight threads a standard feature.

> **Version note:** This guide focuses on features commonly asked about in Java 8, Java 17 LTS, and Java 21 LTS interviews. A feature may have appeared earlier as a preview; the “standard since” version is noted where important.

## At a glance

| Version | Main theme | Interview examples |
|---|---|---|
| Java 8 | Functional-style programming and modern APIs | Lambdas, streams, `Optional`, `java.time`, default methods |
| Java 17 LTS | Safer data modeling and language improvements | Records, sealed classes, pattern matching for `instanceof`, text blocks |
| Java 21 LTS | Scalable concurrency and expressive data matching | Virtual threads, record patterns, pattern matching for `switch`, sequenced collections |

---

## Java 8

Java 8 was a major release because it made it easier to pass behavior as data and process collections declaratively. It also replaced many error-prone date/time operations with the `java.time` API.

### 1. Lambda expressions

A lambda is a short way to provide the implementation of a functional interface. It removes boilerplate when passing small pieces of behavior to a method.

```java
List<String> names = List.of("Ada", "Grace", "Linus");
names.removeIf(name -> name.startsWith("G"));
```

The expression `name -> name.startsWith("G")` implements the predicate used by `removeIf`.

**Interview point:** Lambdas can capture local variables only when those variables are final or effectively final. Avoid putting complex business logic in a long lambda; extract a named method when it improves readability.

### 2. Functional interfaces

A functional interface has exactly one abstract method, so it can be implemented with a lambda. Java provides common interfaces in `java.util.function`, including `Predicate<T>` (tests a value), `Function<T, R>` (converts a value), `Consumer<T>` (uses a value without returning one), and `Supplier<T>` (provides a value).

```java
Predicate<String> nonEmpty = value -> !value.isBlank();
Function<String, Integer> length = String::length;
```

`@FunctionalInterface` is optional but asks the compiler to check that the interface continues to have one abstract method.

### 3. Method references

A method reference is shorthand for a lambda that calls an existing method. It is useful when the lambda only forwards its input to another method.

```java
List<String> names = List.of("Ada", "Grace");
names.forEach(System.out::println); // same idea as name -> System.out.println(name)
```

Common forms include a static method reference, an instance method on a known object, and an instance method on an arbitrary object of a type.

### 4. Stream API

A stream describes a pipeline of operations over data. Intermediate steps such as `filter` and `map` are lazy; a terminal step such as `toList`, `collect`, or `count` starts the work.

```java
List<String> longNames = names.stream()
    .filter(name -> name.length() > 3)
    .map(String::toUpperCase)
    .toList();
```

Streams do not store data and should generally avoid changing external state. A stream is consumed once. Use a loop when it is clearer, or when control flow and debugging matter more than pipeline brevity.

### 5. `Optional`

`Optional<T>` represents a value that may be absent. It is most useful as a return type when “no result” is a normal outcome.

```java
Optional<User> user = userRepository.findById(id);
String displayName = user.map(User::name).orElse("Guest");
```

Prefer `map`, `orElseGet`, and `orElseThrow` over checking `isPresent()` and then calling `get()`. Remember that `orElse(value)` evaluates `value` eagerly; `orElseGet(supplier)` computes it only when needed.

### 6. Default and static interface methods

An interface can provide a `default` method with an implementation, allowing a new capability to be added without forcing every existing implementation to change. Interfaces can also contain static helper methods.

```java
interface Auditable {
    default String auditLabel() {
        return getClass().getSimpleName();
    }
}
```

When unrelated interfaces provide conflicting defaults, the implementing class must resolve the conflict.

### 7. `java.time` date and time API

Java 8 introduced immutable, clearer date/time types such as `LocalDate`, `LocalTime`, `LocalDateTime`, `Instant`, and `ZonedDateTime`.

```java
LocalDate dueDate = LocalDate.now().plusDays(14);
Instant createdAt = Instant.now();
```

Use `Instant` for a point on the UTC timeline and `ZonedDateTime` when a real time zone matters. Do not treat `LocalDateTime` as a globally unique instant because it has no zone or offset.

### 8. `CompletableFuture`

`CompletableFuture<T>` lets an application compose asynchronous work without immediately blocking for every result. It can transform results, combine independent operations, and handle failures.

```java
CompletableFuture<User> userFuture =
    CompletableFuture.supplyAsync(() -> userService.load(id));

CompletableFuture<String> nameFuture = userFuture.thenApply(User::name);
```

Provide a suitable executor for blocking tasks. The common pool is not automatically the right place for long-running blocking work. See the [complete CompletableFuture guide](../complete/19-completablefuture.md).

---

## Java 17 LTS

Java 17 is a long-term support release and a common production baseline. Its standout interview features make data models more concise and make a fixed set of domain variants easier to express.

### 1. Records

A record is a concise class for data whose main purpose is to carry a fixed set of values. The compiler provides a canonical constructor, accessors, `equals`, `hashCode`, and `toString`.

```java
public record Customer(long id, String name) {}

Customer customer = new Customer(42, "Ada");
System.out.println(customer.name());
```

Records became a standard feature in Java 16, so they are available in Java 17. Their fields are final, but a record is not automatically deeply immutable if a component refers to a mutable object such as a `List`.

### 2. Sealed classes and interfaces

A sealed type restricts which classes may extend or implement it. It is useful when a domain has a known set of alternatives, such as a payment result that can only be success, declined, or pending.

```java
sealed interface PaymentResult permits Paid, Declined {}
record Paid(String receiptId) implements PaymentResult {}
record Declined(String reason) implements PaymentResult {}
```

Every permitted subtype must follow the sealed hierarchy rules (`final`, `sealed`, or `non-sealed`). Sealed classes became standard in Java 17.

### 3. Pattern matching for `instanceof`

Pattern matching combines a type check with a local variable declaration, avoiding a separate cast.

```java
if (value instanceof String text) {
    System.out.println(text.strip());
}
```

The variable is available only in the part of the code where the compiler knows the check succeeded. This feature became standard in Java 16 and is available in Java 17.

### 4. Text blocks

Text blocks make multi-line strings easier to read, especially for SQL, JSON, or test data.

```java
String sql = """
    select id, name
    from customer
    where active = true
    """;
```

Text blocks reduce escaping but do not validate or parameterize SQL. Continue to use prepared statements for values.

### 5. Switch expressions

Switch expressions return a value and use `->` labels, reducing accidental fall-through.

```java
String label = switch (status) {
    case NEW -> "New order";
    case PAID -> "Payment complete";
    case CANCELLED -> "Cancelled";
};
```

Switch expressions became standard in Java 14. They are useful for mapping a closed set of values; avoid turning a large switch into a substitute for an extensible strategy design.

### 6. Strong encapsulation of JDK internals

Java 17 strongly encapsulates many internal JDK APIs. Applications that depended on unsupported internals may need to move to supported APIs or explicitly revisit module access.

**Interview point:** Prefer documented APIs over `sun.*` or reflective access to JDK internals. Strong encapsulation improves maintainability and security but can expose old compatibility assumptions during upgrades.

---

## Java 21 LTS

Java 21 is a long-term support release with a major improvement for high-concurrency applications: virtual threads. It also adds standard pattern-matching features and collections operations that make common code more direct.

### 1. Virtual threads

A virtual thread is a lightweight thread managed by the JVM. It makes it practical to use a simple blocking style for many concurrent I/O tasks without creating one expensive operating-system thread per task.

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<String> result = executor.submit(() -> callRemoteService());
    System.out.println(result.get());
}
```

Virtual threads became a standard feature in Java 21. They help with tasks that spend time waiting for I/O; they do not make CPU-heavy work faster. Use limits such as connection pools and rate limits to protect downstream systems—virtual threads do not create unlimited database capacity.

### 2. Record patterns

Record patterns let code unpack record components while checking the record's type.

```java
if (value instanceof Customer(long id, String name)) {
    System.out.println(id + ": " + name);
}
```

This reduces repeated accessor calls and makes nested data matching easier. Record patterns became standard in Java 21.

### 3. Pattern matching for `switch`

A switch can match the type and shape of an object, not only constants and enums.

```java
static String describe(Object value) {
    return switch (value) {
        case Integer number -> "number: " + number;
        case String text -> "text: " + text;
        case null -> "no value";
        default -> "other";
    };
}
```

Pattern matching for switch became standard in Java 21. Carefully consider `null`, default branches, and type hierarchy coverage so new variants do not silently take an unintended path.

### 4. Sequenced collections

Sequenced collections provide a common way to work with collections that have a defined encounter order. APIs such as `getFirst`, `getLast`, and `reversed` reduce implementation-specific code.

```java
List<String> names = new ArrayList<>(List.of("Ada", "Grace", "Linus"));
String first = names.getFirst();
String last = names.getLast();
```

These APIs are helpful for ordered collections; they do not make unordered collections such as `HashSet` ordered. See [Collections hierarchy and internal structures](collections.md#13-what-are-sequenced-collections-in-java-21) for examples and cache/concurrency comparisons.

### 5. Generational ZGC

Java 21 made generational ZGC available as a standard collector option. It separates young and old object lifetimes to improve collection efficiency for workloads with many short-lived objects.

**Interview point:** Select a garbage collector based on measured latency, throughput, heap size, and operational goals—not merely because a newer collector exists.

### 6. Structured concurrency and scoped values

In Java 21, structured concurrency and scoped values were preview APIs, not final standard APIs. Structured concurrency groups related child tasks so cancellation and failure can be managed as one operation. Scoped values provide a controlled way to share immutable data with related work.

> Preview APIs can change between Java releases and may require preview enablement. Confirm the status for the exact JDK version before using them in production.

---

## Choosing between these versions in an interview

| Requirement | Useful feature | Why |
|---|---|---|
| Filter and transform collection data | Java 8 streams | Describes the steps without manual temporary collections |
| Represent a small immutable DTO | Java 17 records | Removes repetitive constructor/accessor/equality code |
| Model a fixed set of domain variants | Java 17 sealed types | Makes allowed subtypes explicit |
| Handle many concurrent I/O requests | Java 21 virtual threads | Keeps blocking-style code with lower thread overhead |
| Process different record variants | Java 21 pattern switch | Combines type checks and dispatch in one expression |
| Represent dates and time zones safely | Java 8 `java.time` | Uses immutable types and explicit zone/instant semantics |

## Common interview pitfalls

- Saying records are deeply immutable; their components may point to mutable objects.
- Saying virtual threads make CPU-bound algorithms faster; their main benefit is scalable blocking I/O.
- Treating all Java 21 features as final; some concurrency APIs were preview features in Java 21.
- Using `LocalDateTime` when a timestamp must identify a global instant.
- Assuming streams are always faster or clearer than loops.
- Confusing the version a feature became standard with the version in which it first appeared as a preview.

## Related guides

- [Modern Java quick guide](modern-java.md)
- [Records and Generics](../complete/20-records-generics.md)
- [Concurrency](../complete/09-concurrency.md)
- [CompletableFuture and Asynchrony](../complete/19-completablefuture.md)
- [JVM Memory and Garbage Collection](../complete/03-memory-gc.md)
- [Official Java Documentation](https://docs.oracle.com/en/java/)

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
