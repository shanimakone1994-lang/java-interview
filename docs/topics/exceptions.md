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

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
