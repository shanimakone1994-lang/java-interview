# 07. Exceptions

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. Checked vs unchecked
Checked exceptions extend `Exception` and must be caught or declared by callers, while unchecked exceptions extend `RuntimeException` and do not have compile-time propagation requirements. Checked exceptions communicate recoverable conditions that the caller may explicitly handle, while unchecked exceptions often represent programming or invalid-state failures. The category influences API contracts and exception-heavy control flow. Choosing between them should reflect realistic recovery, not style alone.
**Mechanism / trade-off:** Checked failure is explicit; unchecked failure propagates to a boundary.
**Depth:** Junior: compiler. Middle: recovery. Senior: API evolution.
**Pitfalls / follow-up:** Excess checked wrapping pollutes APIs and hides real failure handling.

## 2. Checked exception
A checked exception is appropriate when every caller can realistically recover or should explicitly decide whether to continue. It becomes part of method signature and compile-time contract. It can communicate I/O, parsing, or external service failures that are distinguishable from programming bugs. It should not be used for expected invalid argument checks in modern APIs unless recovery is meaningful.
**Mechanism / example:** A file read may offer a retry or alternate source.
**Depth:** Junior: catch or declare. Middle: translate. Senior: API ergonomics.
**Pitfalls / follow-up:** Catching and wrapping every checked exception as `RuntimeException` removes caller choices unnecessarily.

## 3. Unchecked exception
An unchecked exception indicates a runtime violation or failure that is not handled at every call site. It is suitable for invalid arguments, broken state, and programming contract failures. The caller may catch it at a boundary if recovery is possible, but it is not required in signatures. Unchecked exceptions simplify APIs but can hide operational failure types.
**Mechanism / example:** `IllegalArgumentException` for invalid input and `IllegalStateException` for lifecycle violations.
**Depth:** Junior: RuntimeException. Middle: domain. Senior: API contract.
**Pitfalls / follow-up:** An unchecked checked-I/O translation can hide retry and diagnosis if it loses the cause.

## 4. Exceptions always handled
Unchecked exceptions do not require every call site to catch or declare them, while checked exceptions do. A JVM-level `Error` is also unchecked and should generally not be caught by normal application logic. The caller can handle an exception locally or declare it to a higher level. A framework boundary may translate it to an error response.
**Mechanism / trade-off:** Compile-time handling for checked; runtime catch for unchecked.
**Depth:** Junior: checked declaration. Middle: boundary. Senior: domain translation.
**Pitfalls / follow-up:** “Unhandled” can still mean it propagates to a framework that maps it correctly.

## 5. Top hierarchy
`Throwable` is the root of Java exceptions and errors. `Exception` represents conditions generally handled by application code, while `Error` represents serious JVM or system conditions. `RuntimeException` is an unchecked subclass. Catching broad Throwable is usually unsafe.
**Mechanism / trade-off:** Catch `Exception` for application recovery; catch `Throwable` only for cleanup or framework-level code.
**Depth:** Junior: hierarchy. Middle: catch order. Senior: JVM errors.
**Pitfalls / follow-up:** Catching `OutOfMemoryError` and continuing can worsen system failure.

## 6. Throwable
`Throwable` is the base class for objects that can be thrown or caught, including `Exception` and `Error`. It stores a message, cause, stack trace, and suppressed exceptions. Custom application exceptions usually extend `Exception` or `RuntimeException`, not `Throwable` directly. Catching it requires careful cause and cleanup handling.
**Mechanism / example:** `getSuppressed()` reveals resource-close failures.
**Depth:** Junior: base. Middle: cause. Senior: framework policy.
**Pitfalls / follow-up:** Throwing `Throwable` directly bypasses normal exception hierarchy assumptions.

## 7. Error vs Exception
`Error` represents serious JVM or environment failures such as memory exhaustion or linkage problems, while `Exception` represents conditions application code can reasonably handle. Errors normally are not caught in business logic. Exceptions can be checked or unchecked. Catching every `Throwable` can hide system state and prevent shutdown.
**Mechanism / trade-off:** Recover only from documented exceptions; allow JVM errors to surface.
**Depth:** Junior: severity. Middle: catch policy. Senior: infrastructure.
**Pitfalls / follow-up:** `StackOverflowError` and `OutOfMemoryError` are not normal recoverable domain failures.

## 8. finally guarantee
A `finally` block executes during normal or exceptional control flow as the try/catch region exits. It can fail to execute under JVM termination, thread death, or a fatal noncontinuing process state. It is useful for cleanup but must not replace try-with-resources. It can also override or suppress exceptions incorrectly.
**Mechanism / trade-off:** Resource cleanup belongs in try-with-resources or a careful finally.
**Depth:** Junior: always execute. Middle: suppression. Senior: shutdown.
**Pitfalls / follow-up:** Returning or throwing from finally can replace the original outcome.

## 9. try-with-resources
Try-with-resources declares `AutoCloseable` resources and closes them in reverse declaration order after try/catch/finally logic. Close failures are attached as suppressed exceptions while the primary failure remains visible. This prevents resource leaks and removes repetitive close code. It also keeps close exceptions correlated with the original cause.
**Mechanism / example:** `try (var in = open(); var out = open())` closes out first then in.
**Depth:** Junior: close safely. Middle: suppressed. Senior: custom resource.
**Pitfalls / follow-up:** Resources should not outlive the try scope or be reused elsewhere unsafely.

## 10. Resource requirements
A try-with-resources variable must implement `AutoCloseable`, optionally with a close exception. `Closeable` extends `AutoCloseable` for I/O and declares `IOException`. Resources are evaluated in declaration order and close in reverse order. Close methods should be idempotent enough for reliable cleanup.
**Mechanism / trade-off:** General resources use AutoCloseable; I/O resources use Closeable.
**Depth:** Junior: interface. Middle: close order. Senior: custom lifecycle.
**Pitfalls / follow-up:** A close method that throws a runtime exception can hide earlier close failures unless suppressed.

## 11. AutoCloseable
`AutoCloseable` defines `close()` for resources that require release after use. Try-with-resources invokes it automatically. Its close method may throw `Exception`, unlike `Closeable` narrowing to `IOException`. It is not limited to files and can represent locks or remote handles.
**Mechanism / example:** Implement close for a connection pool lease or lock.
**Depth:** Junior: close. Middle: try-with. Senior: custom lifecycle.
**Pitfalls / follow-up:** Releasing only half of a resource can leave partial state.

## 12. AutoCloseable vs Closeable
`Closeable` is an I/O-focused subtype of `AutoCloseable` whose `close` may narrow the exception to `IOException`. `AutoCloseable` is generic and has broad `close() throws Exception`. `Closeable` can also mark an I/O resource as closeable by streams. Both support try-with-resources.
**Mechanism / trade-off:** Use AutoCloseable for general resources and Closeable for streams or I/O.
**Depth:** Junior: distinction. Middle: exceptions. Senior: API design.
**Pitfalls / follow-up:** A Closeable implementation should ensure repeated close calls are safe.

## 13. Custom exceptions
Custom exceptions provide a domain-specific name and extra context for an application failure. They can distinguish recoverable categories and make API translation predictable. Most custom exceptions extend `RuntimeException` unless checked recovery is a clear requirement. Constructors should preserve message and cause.
**Mechanism / example:** `InsufficientFundsException` carries account and amount context.
**Depth:** Junior: custom type. Middle: cause. Senior: stable contract.
**Pitfalls / follow-up:** Too many exceptions and sensitive payload fields create brittle APIs.

## 14. When custom exceptions
Create custom exceptions when callers need to distinguish or recover from a specific domain state. They are less useful if the same low-level exception is sufficient. A custom type can include stable code and structured context. It should be documented at the API boundary.
**Mechanism / trade-off:** One domain exception can reduce catch-all logic.
**Depth:** Junior: meaningful. Middle: context. Senior: taxonomy.
**Pitfalls / follow-up:** Creating an exception for every validation field adds noise.

## 15. Exception or RuntimeException
Use unchecked `RuntimeException` for invalid input and programming or state violations in most modern APIs. Use checked `Exception` only when callers are expected to recover and the language contract helps that decision. Many frameworks translate both at a boundary. Consistency matters more than category preference.
**Mechanism / trade-off:** Recoverable external I/O may remain checked; business invalid state is often unchecked.
**Depth:** Junior: common choice. Middle: policy. Senior: API compatibility.
**Pitfalls / follow-up:** “Never checked exceptions” is a convention, not a Java rule.

## 16. Stack trace
A stack trace records exception type, message, and method frames from throw through propagation. It is essential for diagnosis but may contain sensitive or noisy context. New stack traces are comparatively expensive. Logging the cause and stack once is better than repeatedly rethrowing and printing.
**Mechanism / example:** Trace frames show the failing call path and source line.
**Depth:** Junior: call path. Middle: cause. Senior: sampling.
**Pitfalls / follow-up:** Rewrapping an exception without preserving cause loses diagnosis.

## 17. printStackTrace
`printStackTrace` writes the trace to stderr and should usually be avoided in production. It bypasses structured logging and may expose secrets or create noisy output. It is useful for a console or debugger. Production code should log a message and exception once at an appropriate boundary.
**Mechanism / trade-off:** Logs include correlation and structured fields; printStackTrace does not.
**Depth:** Junior: avoid. Middle: logger. Senior: telemetry.
**Pitfalls / follow-up:** Printing many traces can add latency and storage cost.

## 18. Log exceptions
Log a concise message, relevant safe context, correlation ID, and exception object at the point that owns the failure. Avoid logging the same exception at every layer. Use severity based on user and system impact. Never log credentials or personal data unnecessarily.
**Mechanism / example:** Log a payment failure code and order ID rather than card details.
**Depth:** Junior: message. Middle: once. Senior: structured telemetry.
**Pitfalls / follow-up:** Duplicate logs make retries look like separate failures.

## 19. Exception wrapping
Exception wrapping translates a low-level cause into a domain or API exception. It adds context and hides implementation details while preserving the original cause. The wrapper should include only safe, actionable details. Wrapping is especially useful at service boundaries.
**Mechanism / example:** Translate `SQLException` into `RepositoryUnavailableException` with the SQL exception as cause.
**Depth:** Junior: wrap. Middle: cause. Senior: domain contract.
**Pitfalls / follow-up:** Wrapping every exception as one generic type can make recovery impossible.

## 20. Swallow exception
Swallowing an exception means catching it and doing no meaningful recovery or logging. It hides failure and makes state inconsistent or diagnosis impossible. A catch may intentionally ignore a documented benign condition, but that behavior should be explicit. Empty catches are unsafe by default.
**Mechanism / trade-off:** Log, recover, retry, or rethrow instead of silently continue.
**Depth:** Junior: no empty catch. Middle: documented. Senior: telemetry.
**Pitfalls / follow-up:** A swallowed close or rollback exception can leave resources incomplete.

## 21. throws
The `throws` clause declares checked exception types a method may propagate to its caller. It is a compile-time signature contract and can list a common supertype or alternatives. Unchecked exceptions need not be declared. A public method should avoid exposing implementation-specific types.
**Mechanism / example:** `load() throws IOException, ParseException`.
**Depth:** Junior: declaration. Middle: translation. Senior: API stability.
**Pitfalls / follow-up:** Declaring `Exception` broadly removes useful recovery information.

## 22. Throw checked without throws
A method cannot normally throw a checked exception without catching it or declaring it in `throws`. It can wrap it in an unchecked exception or throw a subtype declared in another signature context. `sneakyThrow` tricks exist but are unsafe and bypass API intent. The normal design is explicit declaration or domain translation.
**Mechanism / trade-off:** Declare a checked contract or wrap for a runtime API.
**Depth:** Junior: catch or declare. Middle: wrap. Senior: API boundary.
**Pitfalls / follow-up:** Sneaky throw can surprise callers and framework exception handling.

## 23. Exception in finally
A new exception thrown in finally may replace or mask the primary exception from try/catch. Proper resource APIs attach close exceptions as suppressed rather than replacing the primary one. The code should log or rethrow carefully. Avoid throwing in cleanup unless it is the only meaningful failure.
**Mechanism / example:** try-with-resources preserves primary failure and adds close failure as suppressed.
**Depth:** Junior: masking. Middle: suppressed. Senior: cleanup policy.
**Pitfalls / follow-up:** `finally` returning a value does not preserve an exception in Java.

## 24. Suppressed exceptions
Suppressed exceptions are stored as secondary failures on a primary exception. Try-with-resources adds close failures to `getSuppressed()`. They provide complete diagnosis without replacing the original failure. Custom code can also call `addSuppressed` carefully.
**Mechanism / trade-effect:** Keep primary cause and attach secondary cleanup failures.
**Depth:** Junior: resource close. Middle: API. Senior: telemetry.
**Pitfalls / follow-up:** Logging only `getMessage` can omit suppressed exceptions.

## 25. Multiple catch blocks
Multiple catch blocks handle related or unrelated exception types separately. They must be ordered from subtype to supertype. Each block can apply a distinct recovery or logging policy. Catch only exceptions whose handling differs, or use multi-catch for identical handling.
**Mechanism / trade-off:** Specific catches support recovery; broad catches support boundary translation.
**Depth:** Junior: catch order. Middle: multi-catch. Senior: policy.
**Pitfalls / follow-up:** Catching broad `Exception` before specific subclass is unreachable or masks intent.

## 26. Multi-catch
Multi-catch combines unrelated alternatives in one catch block, for example `IOException | SQLException`. Each alternative must not be a subclass of another. It reduces duplicate handling code when the recovery is identical. It may make the exception variable effectively final.
**Mechanism / example:** `catch (TimeoutException | IOException ex) { retry... }`.
**Depth:** Junior: syntax. Middle: alternatives. Senior: API classification.
**Pitfalls / follow-up:** Unrelated alternatives can hide that callers should handle each class differently.

## 27. Catch order
Catch blocks must be ordered from most specific subclass to least specific supertype. Java reports unreachable code for a superclass catch before a subclass catch. The order is essential for compiler correctness. It also expresses exception-handling priority.
**Mechanism / trade-off:** Specific recovery first, generic fallback last.
**Depth:** Junior: subtype. Middle: unreachable. Senior: framework catches.
**Pitfalls / follow-up:** A multi-catch alternative cannot be a subclass of another alternative.

## 28. Re-throw
Re-throwing can preserve the original exception or wrap it with more context. `throw ex` preserves the same object, while `throw new DomainException(..., ex)` creates a higher-level contract with cause. A rethrow should not add noise or duplicate logging. The recovery boundary should decide translation.
**Mechanism / trade-off:** Preserve implementation cause for diagnosis or translate for API clients.
**Depth:** Junior: throw ex. Middle: wrap. Senior: boundary.
**Pitfalls / follow-up:** Logging and then rethrowing at every layer creates duplicate telemetry.

## 29. Exception chaining
Exception chaining stores the original exception as cause using a constructor or `initCause`. It preserves diagnosis across domain or API boundaries. The wrapper should have a clear message and safe context. Cause chains should be logged once rather than reconstructed repeatedly.
**Mechanism / example:** `new PaymentException(code, cause)`.
**Depth:** Junior: cause. Middle: wrap. Senior: structured logs.
**Pitfalls / follow-up:** A cyclic or excessive cause chain may make logs noisy and unsafe.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
