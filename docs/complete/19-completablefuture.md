# 19. CompletableFuture & Asynchrony

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. CompletableFuture vs Future
`Future` represents a result that may complete later and provides blocking `get`, `isDone`, and cancellation operations. `CompletableFuture` extends that model with callbacks and fluent composition, so a caller can attach transformations and exception recovery without blocking. It can also be completed explicitly with a value or exception. This makes it suitable for building asynchronous pipelines, while a plain `Future` is only an eventual-result handle.

**Mechanism / trade-off:** `Future.get()` waits and is simple but occupies the calling thread. `CompletableFuture` resumes dependent stages when the stage completes.

**Depth:** Junior: Future vs CompletableFuture. Middle: chain callbacks. Senior: control executors and exception propagation.

**Pitfalls / follow-up:** Calling `join` or `get` at a pipeline's end does not make the preceding work non-blocking.

## 2. Advantages over Future
`CompletableFuture` supports then/apply/accept/run-style callbacks and can compose dependent stages without nested blocking. It provides `allOf`, `anyOf`, exception recovery, and manual completion, reducing the need to return custom listener or callback objects. The API is also composable: stages can be joined, transformed, or recovered independently. These advantages reduce boilerplate but require care around executor selection and exception boundaries.

**Mechanism / trade-off:** A stage can return a nested future and use `thenCompose` to flatten it. Independent stages can be aggregated after they complete.

**Depth:** Junior: callbacks and chaining. Middle: combine futures. Senior: diagnose executor and completion semantics.

**Pitfalls / follow-up:** Non-blocking composition can still deadlock or starve if all callbacks use a limited pool.

## 3. Already-completed future
`completedFuture(value)` creates a successful future that is already complete, while a failed stage can be represented with `failedFuture(error)` in versions that provide it or `completeExceptionally`. These factories are useful for implementing fallback methods or for test doubles that match an asynchronous API. They preserve type and completion semantics without creating or submitting a background task. Callers can attach normal and exceptional callbacks exactly as they would for a later-completing future.

**Mechanism / example:** A cache hit can return `CompletableFuture.completedFuture(cached)`, while a cache miss starts an asynchronous load.

**Depth:** Junior: recognize factory methods. Middle: use in fallback APIs. Senior: control eager versus lazy completion.

**Pitfalls / follow-up:** An already-completed future may execute dependent callbacks on the calling thread depending on the method used.

## 4. thenApply vs thenCompose
`thenApply` synchronously transforms the value of a stage and wraps the returned value in a new `CompletableFuture`. `thenCompose` accepts a function that itself returns a future and flattens the result so the caller receives one future rather than a nested future. The correct method depends on whether the next operation is plain transformation or asynchronous work. Choosing incorrectly can produce `CompletableFuture<CompletableFuture<T>>` or unnecessary manual flattening.

**Mechanism / trade-off:** `thenApply(v -> v.length())` is one-result mapping; `thenCompose(v -> load(v))` is sequential asynchronous composition.

**Depth:** Junior: map versus flatten. Middle: chain HTTP or database stages. Senior: analyze callback threads and backpressure.

**Pitfalls / follow-up:** `thenApplyAsync` and `thenComposeAsync` may change where work runs and must use suitable executors.

## 5. thenAccept and thenRun
`thenAccept` consumes the completed value and returns a stage with no meaningful result. `thenRun` executes a continuation after completion but does not receive the previous value. Both are terminal-style callbacks when no further value must be produced, though they still return stages for later exception handling or dependency control. They are useful for side effects such as logging or publishing a notification.

**Mechanism / trade-off:** `thenAccept` maps a result to consumption, while `thenRun` is a completion-action. Both should keep side effects explicit.

**Depth:** Junior: consumer versus no argument. Middle: isolate side effects. Senior: add observability and idempotency.

**Pitfalls / follow-up:** Side effects should not be assumed transactional and may execute even when the source completed exceptionally unless guarded.

## 6. Exception handling
An exceptional stage skips normal success callbacks until a recovery callback is applied. `exceptionally` converts an error into a fallback value, `handle` processes success or failure together, and `whenComplete` observes an outcome without necessarily replacing it. The recovery placement matters because callbacks downstream of recovery receive a successful result while those placed before it observe the original failure. Preserve the original cause when creating a domain exception or fallback message.

**Mechanism / trade-off:** `handle` is most versatile, but `exceptionally` is clearer for a fallback-only policy. `whenComplete` is better for logging or metrics.

**Depth:** Junior: use exceptionally. Middle: choose handle and whenComplete. Senior: preserve structured causes and retry boundaries.

**Pitfalls / follow-up:** A recovery callback can itself throw, completing the returned stage exceptionally for later stages.

## 7. handle vs exceptionally vs whenComplete
`handle(BiFunction)` is invoked for both successful and exceptional outcomes and can transform either result. `exceptionally(Function)` is invoked only for failures and returns a replacement value. `whenComplete(BiConsumer)` observes an outcome but does not consume the result as a transformed value, so it is mainly for side effects or logging. Their placement determines which exceptions later stages receive.

**Mechanism / example:** Use `handle` to convert timeout to a fallback; use `whenComplete` to record latency; use `exceptionally` to map an error to `UNKNOWN`.

**Depth:** Junior: distinguish callbacks. Middle: implement fallback. Senior: design typed error contracts.

**Pitfalls / follow-up:** Throwing from `whenComplete` can change the completion state of the new stage.

## 8. Combine results
Independent futures can be combined with `thenCombine`, `allOf`, or `allOf` plus individual joins. `thenCombine` joins two stages with a function, while `allOf` waits for every supplied stage and does not expose a typed collection itself. `anyOf` returns whichever stage completes first. The result structure should be explicit because it determines whether partial success is accepted.

**Mechanism / trade-off:** `allOf` makes fan-out requests easy; individual futures remain available for extracting values. `anyOf` is useful for fastest successful-source lookup.

**Depth:** Junior: use thenCombine. Middle: implement allOf aggregation. Senior: handle partial failure and hedging.

**Pitfalls / follow-up:** `allOf` can complete with failures in some branches; it does not cancel remaining work or inherently aggregate errors.

## 9. allOf
`allOf` completes when all supplied stages complete, regardless of success or exceptional completion. It is useful for starting multiple independent operations and waiting for the aggregate boundary. Individual values are normally retrieved from each original future after `allOf` completes, or transformed by thenApply. `allOf.join()` may expose the first encountered exceptional completion rather than a complete aggregate of all failures.

**Mechanism / trade-off:** For service A/B/C reads, start all three first and then aggregate successful DTOs, recording per-source exceptions.

**Depth:** Junior: wait for all. Middle: aggregate values. Senior: add partial-failure and timeout policy.

**Pitfalls / follow-up:** Do not assume `allOf` waits for result-producing side effects to be durable or that late branches will be cancelled.

## 10. anyOf
`anyOf` completes when the first supplied future completes and exposes that future's outcome. It is used for fastest-response hedges, redundant reads, or cancellation among alternatives. If the first completion is an exception, the aggregate may complete exceptionally even if another successful source exists. The application therefore often needs a loop or a recovery strategy to select successful candidates.

**Mechanism / trade-off:** Two replicas can be queried and the faster response chosen, but duplicate work and cost must be considered.

**Depth:** Junior: fastest completion. Middle: filter successful candidates. Senior: combine hedging with budgets and capacity limits.

**Pitfalls / follow-up:** `anyOf` alone is not a timeout mechanism and does not automatically cancel losers.

## 11. thenApply vs thenApplyAsync
`thenApply` may execute in the thread that completes the previous stage or in the current thread if the stage is already complete. `thenApplyAsync` submits the continuation to the supplied executor or the common ForkJoinPool. The choice affects scheduling, thread affinity, isolation, and load. Use the async variant for work that should run outside a completion thread, especially blocking or CPU-heavy work.

**Mechanism / trade-off:** The synchronous variant reduces scheduling overhead for trivial transformations. The async variant requires executor capacity and rejection handling.

**Depth:** Junior: difference in executor use. Middle: use custom executors. Senior: protect completion threads and tune pools.

**Pitfalls / follow-up:** Async callbacks can delay or reject work, and context propagation may require framework support.

## 12. Default async pool
CompletableFuture's async methods use the common ForkJoinPool unless an executor is supplied explicitly. That pool is shared with other library operations and parallel streams, so blocking work can consume shared capacity. The common pool is useful for short CPU work but is usually inappropriate for database or network I/O. Explicit executors make concurrency limits and shutdown behavior visible.

**Mechanism / trade-off:** A dedicated I/O pool can limit outbound requests and protect application threads. A CPU pool should match processor parallelism.

**Depth:** Junior: know common pool exists. Middle: supply bounded executor. Senior: tune pools for the workload and monitor saturation.

**Pitfalls / follow-up:** Reusing one unlimited pool for every dependency can remove backpressure and amplify overload.

## 13. Custom Executor
A custom executor controls thread count, queue size, thread naming, rejection policy, and shutdown. It can isolate blocking I/O or expensive CPU work from the common pool and completion callbacks. The executor should be bounded because unbounded queues merely hide overload and can create excessive memory or request concurrency. Supplying the executor as the async method parameter makes scheduling explicit.

**Mechanism / example:** `supplyAsync(loadTask, ioExecutor)` and `thenApplyAsync(transform, cpuExecutor)` separate resource-intensive stages.

**Depth:** Junior: pass an executor. Middle: size bounded pools. Senior: define overload and dependency isolation.

**Pitfalls / follow-up:** One pool cannot safely solve every downstream capacity problem, and rejected tasks need a fallback policy.

## 14. Blocking vs non-blocking
Blocking code waits for an operation and retains a thread while it is waiting. Non-blocking code initiates or registers work and resumes later through a callback or event loop. CompletableFuture helps express non-blocking composition, but calling `get`, `join`, or a blocking I/O method inside callbacks still introduces blocking. The model should match the underlying network and executor capabilities.

**Mechanism / trade-off:** Reactive drivers and asynchronous HTTP clients integrate naturally. JDBC calls may require a dedicated pool or virtual-thread execution.

**Depth:** Junior: identify blocking calls. Middle: place blocking work on I/O executors. Senior: analyze thread starvation and backpressure.

**Pitfalls / follow-up:** A CompletableFuture is not itself a reactive stream or guarantee that I/O will be asynchronous.

## 15. Why avoid blocking in chains
Blocking callbacks can occupy worker threads needed to complete other stages or to drain event loops. If downstream completion is waiting for the blocked thread, cycles or timeouts can cause apparent deadlocks. Blocking also removes the benefit of asynchronous scheduling and may increase latency under load. It should be placed at a defined boundary or replaced by asynchronous APIs where supported.

**Mechanism / trade-off:** Join outside the chain at the application boundary is simpler but must not occur on a constrained event-loop thread.

**Depth:** Junior: avoid get/join inside callbacks. Middle: isolate blocking executors. Senior: prove pool and latency budgets.

**Pitfalls / follow-up:** Virtual threads reduce thread cost but do not remove downstream I/O limits or lock contention.

## 16. Parallel microservice requests
Parallel service calls should be independent, bounded, and equipped with a shared deadline. Create the futures, assign a dedicated executor or async client, and aggregate with `allOf` or typed helper methods. Per-request timeouts should remain shorter than the caller's overall timeout so the pipeline has time to return an error. Partial-success policy and cancellation behavior must be stated before implementation.

**Mechanism / trade-off:** Calling A and B concurrently reduces wall time but increases peak downstream load and may require hedging prevention.

**Depth:** Junior: create independent futures. Middle: allOf with timeout. Senior: bulkhead, circuit, and partial response policy.

**Pitfalls / follow-up:** A shared dependency timeout does not automatically cancel a non-cooperative HTTP or I/O operation.

## 17. supplyAsync
`supplyAsync` submits a `Supplier` that produces a value and returns the future representing that value. It is useful for work that must run in an executor and should create no nested future in the supplier. If the supplier throws, the resulting future completes exceptionally rather than the calling thread receiving the exception. The overload with an executor is preferable when blocking or shared-pool isolation matters.

**Mechanism / example:** `supplyAsync(() -> client.getProfile(id), ioExecutor)` begins work asynchronously and captures exceptions.

**Depth:** Junior: submit a producer. Middle: supply bounded executor. Senior: propagate context and cancellation.

**Pitfalls / follow-up:** Do not submit every trivial operation to the pool; scheduling overhead can exceed the work.

## 18. Cancellation
`cancel` completes a stage exceptionally with cancellation and attempts to propagate that state to dependents. It does not guarantee that a running task stops or that external I/O will be interrupted. Cooperative tasks should check interruption and no longer publish side effects after cancellation. Completion-based cancellation also differs from true resource closure, so each asynchronous client needs its own cancellation support.

**Mechanism / trade-off:** `cancel(true)` may interrupt a task; `cancel(false)` marks it cancelled without necessarily interrupting it.

**Depth:** Junior: explain cancel propagation. Middle: test interruptible work. Senior: enforce idempotency and ownership of resources.

**Pitfalls / follow-up:** A cancelled future can still leave an HTTP request, database call, or message publish running.

## 19. Exceptions in chains
When a stage completes exceptionally, dependent normal transformations are skipped until a recovery callback returns a new successful result. Recovery callbacks run on the stage that failed, and their exception becomes the outcome of the downstream stage. Without recovery, `join` or `get` exposes a wrapped completion exception. Therefore, exception handling should be placed at the layer that knows how to translate or retry the failure.

**Mechanism / trade-off:** Retry and fallback should be bounded and exclude permanent validation failures. `handle` can also convert the error to a typed response.

**Depth:** Junior: normal stages skip. Middle: recover or retry. Senior: classify transient and permanent errors.

**Pitfalls / follow-up:** Retrying an entire chain can duplicate side effects unless operations are idempotent.

## 20. Reusing futures
A `CompletableFuture` may be reused as the source for several dependent callbacks because completion is shared. However, each callback creates a new stage, and recovery on one branch does not rewrite the original future for other branches. Terminal actions should avoid mutable state and interpret the completion state of the exact stage they observe. Shared futures are useful for cache stamps, fan-out, and deduplication.

**Mechanism / trade-off:** Two consumers may attach separate logging and fallback callbacks to the same successful source.

**Depth:** Junior: branch chains. Middle: isolate recovery. Senior: use single-flight and duplicate completion controls.

**Pitfalls / follow-up:** Reusing a future does not prevent double execution of downstream callbacks when multiple terminal operations are attached incorrectly.

## 21. Implement timeout
Timeouts can be implemented with Java 9 `orTimeout`, a scheduled executor, or a dedicated library that cancels work and completes a stage. `orTimeout` completes exceptionally after the duration and is easy to read, but the underlying task may continue. A scheduled executor is useful for custom cancellation and compatibility with earlier Java versions. Every timeout should cancel or release the underlying resource when possible.

**Mechanism / example:** `future.orTimeout(250, MILLISECONDS).exceptionally(...)` provides a 250 ms deadline and fallback.

**Depth:** Junior: use orTimeout. Middle: add fallback and cancellation. Senior: tie timeout to end-to-end deadlines.

**Pitfalls / follow-up:** Timeout alone does not stop database or network work unless the client supports cancellation.

## 22. orTimeout
`orTimeout(duration, unit)` completes the future exceptionally with `TimeoutException` if it has not completed within the requested time. The method is composable and should usually be followed by recovery or typed error handling. It does not cancel the underlying computation or open resource, so the application must implement cancellation separately. Timeouts are a client deadline, not an absolute guarantee that work elsewhere stops immediately.

**Mechanism / trade-off:** Combine `orTimeout` with `exceptionally` for fallback or `handle` for metrics. Retain the timeout root for diagnostics.

**Depth:** Junior: explain TimeoutException. Middle: add fallback. Senior: propagate budgets across calls.

**Pitfalls / follow-up:** Relying on wall-clock scheduling alone does not ensure every downstream thread can stop.

## 23. thenCombine vs thenCompose
`thenCombine` joins two already-independent stages and applies a function once both values are available. `thenCompose` is used for a sequential operation whose next future depends on the previous value and flattens the nested future. `thenCombine` expresses parallel fan-out with one result, while `thenCompose` expresses data-dependent sequential stages. Choosing the wrong method can add nested futures or run work before an input is known.

**Mechanism / trade-off:** Combine profile and preferences; compose profile lookup followed by recommendations.

**Depth:** Junior: independent versus dependent. Middle: write both patterns. Senior: minimize fan-out and deadlines.

**Pitfalls / follow-up:** Failure in either combined stage affects the returned stage according to callback semantics.

## 24. Testing CompletableFuture
Tests should control executors and use bounded waits rather than sleeps. Explicitly created futures make it possible to complete successes and failures in a deterministic sequence. Assertions should cover exceptional outcomes, cancellation, recovery, and that blocking work occurs outside response threads. Timeouts and scheduled executors need test clocks or injected schedulers where possible.

**Mechanism / trade-off:** An executor service can be provided to the code under test and shut down in cleanup. A `CountDownLatch` can verify callback timing without arbitrary delay.

**Depth:** Junior: use complete/completeExceptionally. Middle: test executors and callbacks. Senior: add virtual time and load tests.

**Pitfalls / follow-up:** `join()` in tests should be bounded, and callback-only assertions may miss background task completion.

## 25. CompletableFuture vs reactive programming
`CompletableFuture` represents a single future result and is excellent for a one-shot call, aggregation, or transformation chain. Reactive streams represent potentially many values and support backpressure, cancellation, and continuous composition. CompletableFuture can be used inside a reactive application as an adapter, but it is not ideal for thousands of streaming events or a flow that must control demand. The choice depends on cardinality and the need to pause upstream work.

**Mechanism / trade-off:** Use CompletableFuture for one profile or payment result; use Reactor/Flow for event streams and paged backpressure.

**Depth:** Junior: one result versus stream. Middle: adapt APIs. Senior: manage backpressure and context propagation.

**Pitfalls / follow-up:** Returning an unbounded stream or thousands of individual futures can overwhelm downstream systems.

## 26. join vs get
`join` blocks until completion and throws an unchecked `CompletionException` for exceptional futures. `get` also blocks but declares checked interruption and execution exceptions, preserving Java method signatures for callers. `get` should be interrupted by restoring the thread interruption status when appropriate. Both methods are useful at application boundaries but generally undesirable inside callback chains.

**Mechanism / trade-off:** `join` is convenient in lambda-based code, while `get(timeout, unit)` is easy to use with a deadline and checked exceptions.

**Depth:** Junior: explain differences. Middle: handle interrupted status. Senior: choose a typed async API boundary.

**Pitfalls / follow-up:** Catching `CompletionException` and `ExecutionException` is not the same as analyzing the original cause.

## 27. Manual completion
A future can be completed by `complete(value)`, `completeExceptionally(error)`, or `completeOnTimeout`, subject to version support. Manual completion is useful for bridging callbacks, tests, and APIs that do not expose a native async return. Only the first completion normally determines the final state, and boolean return values indicate whether completion won. The completer should remain the owner of completion semantics to avoid multiple writers.

**Mechanism / example:** A service callback invokes `future.complete(response)` or `future.completeExceptionally(error)`.

**Depth:** Junior: complete with value/error. Middle: bridge callback APIs. Senior: enforce one-owner completion and cancellation.

**Pitfalls / follow-up:** Completing the wrong future or a future more than once can hide races and result state.

## 28. Retry logic
Retry logic should be bounded, asynchronous, and limited to transient failures that are safe to repeat. Exponential backoff with jitter reduces synchronized retries, and a total deadline prevents unbounded chain growth. Permanent validation and authentication failures should not be retried. Idempotency is essential for operations that create external effects, and retries should preserve a unique request key.

**Mechanism / trade-off:** After each transient failure, schedule the next stage, increase the delay, and stop after a maximum attempt count.

**Depth:** Junior: repeat boundedly. Middle: add backoff and classification. Senior: enforce budgets and idempotency across services.

**Pitfalls / follow-up:** Retrying every exception can duplicate payments or exceed downstream capacity.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
