# 08. Stream API

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. Stream advantages
Streams express filtering, mapping, aggregation, and ordering as composable operations. Intermediate operations delay work until a terminal operation consumes the pipeline, and collectors provide common result structures. They support parallel execution for suitable workloads. Declarative code can reduce loops but may obscure simple performance and mutation concerns.
**Mechanism / trade-off:** A pipeline describes what to compute, while the terminal operation starts execution.
**Depth:** Junior: declarative. Middle: lazy/parallel. Senior: cost and side effects.
**Pitfalls / follow-up:** Streams are not always faster than ordinary loops.

## 2. Intermediate vs terminal
Intermediate operations return a stream and defer processing, while terminal operations consume the stream and produce a value or side effect. Examples include `filter` and `map` versus `collect`, `reduce`, or `findFirst`. A stream cannot normally be reused after terminal execution. Terminal operations trigger traversal of lazily composed intermediates.
**Mechanism / trade-off:** Building intermediate operations is cheap; execution begins at terminal operation.
**Depth:** Junior: return. Middle: lazy. Senior: optimization.
**Pitfalls / follow-up:** Calling `.forEach` twice on the same stream is invalid because it is consumed.

## 3. filter
`filter` retains elements for which a predicate returns true. It does not create or modify source elements and can reduce work for later operations. The predicate should be deterministic and free of external mutation. It is an intermediate operation.
**Mechanism / example:** `stream.filter(p -> p.price() > 100)`.
**Depth:** Junior: predicate. Middle: lazy. Senior: state-free.
**Pitfalls / follow-up:** A stateful predicate is unsafe in parallel streams.

## 4. map
`map` transforms each element into one corresponding value. It is lazy and should be pure, returning a new or referenced result without mutating shared state. The type can change between input and output. It differs from `flatMap` because it does not flatten nested streams.
**Mechanism / example:** `persons.stream().map(Person::name)` maps a person to a String.
**Depth:** Junior: one-to-one. Middle: type change. Senior: side effects.
**Pitfalls / follow-up:** Throwing checked exceptions requires wrapping or a helper method.

## 5. collect
`collect` performs a mutable reduction into a collection, map, summary, or custom result. A `Collector` controls supplier, accumulator, combiner, and finisher behavior. It is useful for grouping and joins across stream elements. Collection mutability and concurrency are determined by the collector.
**Mechanism / example:** `collect(Collectors.groupingBy(Order::status))`.
**Depth:** Junior: collector. Middle: grouping. Senior: custom collector.
**Pitfalls / follow-up:** A parallel collector must merge independent containers safely.

## 6. Collector
A collector defines how stream elements are accumulated and how partial results become the final result. Built-in collectors include `toList`, `toSet`, `joining`, `groupingBy`, `partitioningBy`, and summary collectors. They reduce boilerplate and can parallelize when designed for merging. A custom collector should honor supplier, identity, and combination constraints.
**Mechanism / trade-off:** Mutable containers improve accumulation; combiner merges parallel containers.
**Depth:** Junior: built-ins. Middle: collect. Senior: custom.
**Pitfalls / follow-up:** A collector with an incorrectly associative accumulator can fail in parallel.

## 7. flatMap
`flatMap` maps each element to a stream and flattens all resulting elements into one stream. It supports one-to-zero or one-to-many transformations. It is useful for lists nested in records or optional values. The inner streams are consumed as part of traversal.
**Mechanism / example:** `orders.stream().flatMap(o -> o.lines().stream())`.
**Depth:** Junior: flatten. Middle: optional. Senior: parallel cost.
**Pitfalls / follow-up:** Creating streams inside `flatMap` for every element can add overhead.

## 8. map vs flatMap
`map` transforms an element into exactly one result, even if that result is a collection or Optional. `flatMap` treats each result as a stream and emits its contained elements. Therefore map does not flatten nested structures. FlatMap is useful for de-nesting or filtering absent values.
**Mechanism / trade-off:** One input to one output versus one input to zero or many outputs.
**Depth:** Junior: distinction. Middle: nested. Senior: performance.
**Pitfalls / follow-up:** `map(Optional::get)` is risky if optional empty values exist.

## 9. Parallel streams
Parallel streams split stream work across a ForkJoinPool and merge results through the pipeline. They can improve CPU-bound operations on large collections. Ordering, state, and I/O behavior must be considered. Parallelism is not a guarantee of faster execution.
**Mechanism / trade-off:** Splitting and combining have overhead and share the common pool.
**Depth:** Junior: `parallel()`. Middle: workload. Senior: pool and backpressure.
**Pitfalls / follow-up:** Blocking I/O in a common pool can starve other work.

## 10. When parallel
Parallel streams are most useful for large, CPU-intensive, independent operations with enough work to justify splitting. Small collections and I/O-heavy or stateful pipelines may be slower or unsafe. Benchmarks should compare realistic data and hardware. Downstream side effects should be controlled.
**Mechanism / example:** Large numeric transformations may benefit; database calls usually should use bounded executors.
**Depth:** Junior: large CPU. Middle: benchmark. Senior: pool isolation.
**Pitfalls / follow-up:** Parallel streams do not create isolation for shared mutable state.

## 11. Create parallel stream
Call `collection.parallelStream()` or `stream.parallel()` to request parallel execution. The source remains the same collection, and terminal operations determine work. It uses the common ForkJoinPool unless an implementation/custom pool context changes it. The pipeline can switch back with `sequential()` before terminal execution.
**Mechanism / trade-off:** Parallelism is an execution strategy; it is not an order guarantee.
**Depth:** Junior: method. Middle: switch. Senior: pool.
**Pitfalls / follow-up:** `parallel()` on an I/O source can be harmful.

## 12. Parallel pitfalls
Parallel streams can add overhead, share poor common-pool limits, expose mutable state, and change side-effect ordering. Results may depend on encounter order or merge behavior. Exceptions and cancellation are less direct than explicit futures. Parallelism should be measured and isolated.
**Mechanism / example:** Appending to an ArrayList in `forEach` is unsafe unless each thread accumulates separately.
**Depth:** Junior: side effects. Middle: collect. Senior: pool tuning.
**Pitfalls / follow-up:** `peek` should not become application logic in parallel work.

## 13. ForkJoinPool
Parallel streams use the common ForkJoinPool by default, with work stealing across workers. Blocking operations can consume or stall common pool threads. Custom pools require careful integration because stream APIs do not always accept an executor directly. The pool should match CPU versus I/O workload.
**Mechanism / trade-off:** Work stealing improves balance but blocking tasks reduce progress.
**Depth:** Junior: common pool. Middle: I/O. Senior: custom execution.
**Pitfalls / follow-up:** Parallel streams in a web request may compete with other application tasks.

## 14. External variable state
A stream lambda should not mutate external variables because parallel execution makes behavior unsafe and non-deterministic. Captured variables must be final or effectively final. Use collectors or local immutable transformations instead. External state should be explicit and synchronized only where unavoidable.
**Mechanism / example:** Use `collect(Collectors.toList())` rather than `list.add` in `forEach`.
**Depth:** Junior: effectively final. Middle: collectors. Senior: determinism.
**Pitfalls / follow-up:** Synchronizing external mutation does not remove ordering or performance issues.

## 15. Side effects
Side effects mutate outside state or perform I/O during stream traversal. They are discouraged because stream order and parallel execution make them difficult to control. They can execute zero or many times depending on optimization. Pure functions are easier to parallelize and test.
**Mechanism / example:** Logging is observable and should be viewed as a controlled side effect, not data transformation.
**Depth:** Junior: no mutation. Middle: terminal. Senior: observability.
**Pitfalls / follow-up:** `peek` can be removed or reordered by optimizations and should not implement logic.

## 16. Avoid side effects
Avoid side effects by expressing transformations and accumulation through pure functions and collectors. Collectors and reduce operations provide a safe model for result construction. Terminal `forEach` is appropriate for final external output but not for incremental shared state. This improves reproducibility and parallel safety.
**Mechanism / trade-off:** Prefer `collect` for values and `forEach` only for external completion actions.
**Depth:** Junior: pure. Middle: collect. Senior: deterministic parallelism.
**Pitfalls / follow-up:** Reducing a mutable external list can still violate parallel safety.

## 17. reduce
`reduce` combines elements into one value using an identity and associative accumulator, or overload variants without identity. It is suitable for sums and min/max-like operations. Parallel reduction requires associativity and a neutral identity. `reduce` is not an ideal replacement for mutable accumulation.
**Mechanism / example:** `stream.reduce(0, Integer::sum)`.
**Depth:** Junior: identity and accumulator. Middle: associative. Senior: custom reduction.
**Pitfalls / follow-up:** Floating-point reduction can differ by execution and encounter order.

## 18. reduce vs collect
`reduce` combines values into a result and requires associative semantics for parallel correctness. `collect` uses mutable containers and supports three-phase collection, especially for grouping and joining. Collectors are generally better for collections and maps. Reduce is useful for scalar mathematical results.
**Mechanism / trade-off:** Scalar vs mutable accumulation.
**Depth:** Junior: difference. Middle: grouping. Senior: custom parallel.
**Pitfalls / follow-up:** Using `reduce` to build an ArrayList can create poor parallel behavior.

## 19. peek
`peek` performs an action while elements pass through the pipeline, mainly for debugging or observation. It is stateful if it mutates external behavior and may run only at traversal times. It should not implement business logic. Lazy pipelines may call peek zero times if no terminal consumes elements.
**Mechanism / example:** Log an element before filtering for diagnostics.
**Depth:** Junior: observe. Middle: no state. Senior: tracing.
**Pitfalls / follow-up:** `peek` is not an order or side-effect guarantee in parallel streams.

## 20. Reuse Stream
A stream is a one-shot pipeline tied to a source and is consumed after a terminal operation. Reusing it throws an `IllegalStateException`. Create a new stream or store the source collection for repeated pipelines. Reusability is a common source of bugs.
**Mechanism / trade-off:** Rebuild the stream from a collection or re-run the source supplier.
**Depth:** Junior: create again. Middle: terminal. Senior: streamless source API.
**Pitfalls / follow-up:** Intermediate operations do not make the stream reusable.

## 21. Lazy evaluation
Intermediate operations construct an execution plan and do not start traversing the source until a terminal operation. Short-circuiting can stop later traversal. Laziness allows filtering and optimization to avoid unnecessary work. It also means side effects occur at terminal execution.
**Mechanism / example:** `.filter(...).map(...)` on an empty source may never invoke map.
**Depth:** Junior: terminal trigger. Middle: short circuit. Senior: optimization.
**Pitfalls / follow-up:** A lazy stream over a mutable source can observe later source changes.

## 22. Execution start
A terminal operation such as `collect`, `forEach`, `count`, `findFirst`, or `reduce` starts traversal and processing. The pipeline may be optimized and fused, so intermediate operations can execute in a merged pass. Without a terminal operation, no result or side effect is produced. This is a key interview distinction.
**Mechanism / trade-off:** Terminal execution consumes a stream and determines the output.
**Depth:** Junior: terminal triggers. Middle: fusion. Senior: source close.
**Pitfalls / follow-up:** `peek` alone does not execute the pipeline.

## 23. distinct/sorted/limit/skip
`distinct` removes duplicates by equality, `sorted` orders elements, `limit` ends the stream after a count, and `skip` omits a prefix. Stateful or ordering operations can add memory or coordination and may reduce parallel speed. Parallel sorted streams preserve encounter order by default for ordered sources. Limit can short-circuit efficiently with some sources.
**Mechanism / trade-off:** Distinct/sorted require state; limit/skip alter cardinality.
**Depth:** Junior: operations. Middle: state. Senior: parallel.
**Pitfalls / follow-up:** Sorting whole large streams is expensive and may require external storage.

## 24. Short-circuiting
Short-circuit operations stop traversal once a result or termination condition is known. `findFirst`, `findAny`, `anyMatch`, `allMatch`, `noneMatch`, and `limit` are examples. They reduce work for long or infinite streams. Parallel find operations may still perform extra work and not follow a strict encounter order.
**Mechanism / example:** `anyMatch` stops after one matching element.
**Depth:** Junior: stop early. Middle: parallel. Senior: infinite.
**Pitfalls / follow-up:** Side-effect predicates can execute unpredictably in parallel short-circuit operations.

## 25. Match operations
`anyMatch` returns true when any element matches, `allMatch` requires every element, and `noneMatch` requires no element. They are terminal and short-circuiting. Empty streams yield special results: allMatch true, noneMatch true, and anyMatch false. They should use pure predicates.
**Mechanism / trade-off:** Match operations can replace loops and avoid result collection.
**Depth:** Junior: semantics. Middle: empty. Senior: parallel.
**Pitfalls / follow-up:** Stateful predicates break parallel evaluation and repeatability.

## 26. findFirst/findAny
`findFirst` returns the first element in encounter order, while `findAny` may return any element and is optimized for parallel streams. Both return Optional. FindAny is useful when identity is unimportant and parallel speed matters. FindFirst is required for stable ordering.
**Mechanism / trade-off:** Ordered source plus findFirst is deterministic; findAny is flexible.
**Depth:** Junior: Optional. Middle: parallel. Senior: order.
**Pitfalls / follow-up:** Do not compare findAny result across runs in unordered data.

## 27. Collect Stream to Map
Collectors.toMap requires key and value mappers and optionally a merge function and map supplier. Key collisions must be handled explicitly. A merge function decides how duplicate keys combine values. The map supplier controls the result implementation.
**Mechanism / example:** `toMap(User::id, Function.identity(), (old, new) -> new, LinkedHashMap::new)`.
**Depth:** Junior: key/value. Middle: merge. Senior: parallel.
**Pitfalls / follow-up:** Null keys or values can fail depending on map implementation.

## 28. Key collision
A key collision occurs when two stream elements map to the same key. `toMap` throws by default unless a merge function is supplied. The merge policy should define whether to keep latest, combine values, or throw domain-specific errors. Duplicate detection should be explicit for correctness.
**Mechanism / trade-off:** Merge can be deterministic and associative for parallel streams.
**Depth:** Junior: merge. Middle: policy. Senior: data quality.
**Pitfalls / follow-up:** Non-associative merge functions produce order-dependent parallel results.

## 29. Optional in Stream
Optional values should not be returned as collection elements in most APIs, but existing Optionals can be flattened with `flatMap(Optional::stream)` in modern Java. `findFirst` and `findAny` naturally return Optional. It avoids null for absence but must be consumed safely. Optional should represent absence, not an entire collection.
**Mechanism / example:** `stream.flatMap(Optional::stream).map(...)` removes empty values.
**Depth:** Junior: Optional. Middle: flatten. Senior: API design.
**Pitfalls / follow-up:** Using Optional as fields or method parameters can complicate serialization and code.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
