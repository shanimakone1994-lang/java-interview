# 09. Concurrency

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. synchronized vs volatile
`synchronized` provides mutual exclusion and visibility for a critical section, while `volatile` provides visibility and ordering for a field but no compound atomicity. A volatile flag is suitable for one-writer state publication or stop signals, but `volatile count++` still races. Synchronized coordinates larger state changes and establishes happens-before through monitor operations. The choice depends on whether the requirement is visibility or atomic compound behavior.
**Mechanism / trade-off:** Synchronized prevents interleaving; volatile prevents stale read visibility but not read-modify-write races.
**Depth:** Junior: distinction. Middle: monitor. Senior: memory model.
**Pitfalls / follow-up:** Do not replace synchronized compound updates with volatile fields.

## 2. Happens-before
Happens-before is a Java Memory Model guarantee that operations in one thread are ordered and visible to another under specified synchronization. It is created by monitor lock/unlock, volatile access, thread start/join, and other JMM relationships. It does not make every operation globally ordered or automatically thread-safe. The guarantee allows one thread's writes to become safely visible to reads.
**Mechanism / example:** Publishing a final object through volatile may establish visibility for its immutable fields.
**Depth:** Junior: visibility. Middle: HB rules. Senior: JMM reasoning.
**Pitfalls / follow-up:** Concurrent schedule alone is not a happens-before relationship.

## 3. Visibility problem
A visibility problem occurs when threads cache or observe stale shared values because there is no synchronization relationship. The CPU or compiler may reorder or hold values in registers or caches. `volatile`, `synchronized`, final publication, and atomics establish visibility. Visibility is separate from atomicity and liveness.
**Mechanism / trade-off:** Volatile fields establish visibility; locks establish both visibility and mutual exclusion.
**Depth:** Junior: stale read. Middle: JMM. Senior: publication models.
**Pitfalls / follow-up:** Visibility fixes do not protect compound increments.

## 4. Monitor
Every Java object has an intrinsic monitor used by `synchronized`. Acquisition gives exclusive ownership for a critical section and release establishes memory visibility. Reentrant acquisition is allowed by the same thread. Monitor scope should be small enough to avoid blocking unrelated work.
**Mechanism / example:** `synchronized(lock) { update; }` protects state reachable through lock.
**Depth:** Junior: object lock. Middle: reentrant. Senior: contention and escape.
**Pitfalls / follow-up:** Locking on public or framework objects can create unintended contention.

## 5. synchronized internals
The JVM acquires a monitor and records ownership, and it implements synchronization with lightweight or heavyweight mechanisms depending on contention. Method or block synchronization establishes mutual exclusion and memory visibility. The implementation may use biased or thin locks and adapt on contention, but this is an optimization detail. Application code should define a clear lock owner and scope.
**Mechanism / trade-off:** Short locks reduce contention, while public lock objects increase aliasing risk.
**Depth:** Junior: acquire/release. Middle: lock scopes. Senior: monitor optimization.
**Pitfalls / follow-up:** Do not assume every synchronized implementation is a heavyweight OS lock.

## 6. Method vs block
A synchronized instance method locks `this`, and a synchronized static method locks the class object for the duration of the method. A synchronized block locks an explicit object and can protect only a small critical section. Blocks reduce lock scope and can separate unrelated state. Method synchronization is simpler but coarser.
**Mechanism / trade-off:** Private lock is preferred over public `this` or class lock.
**Depth:** Junior: scope. Middle: private lock. Senior: lock granularity.
**Pitfalls / follow-up:** Locking on String constants or public objects invites external contention.

## 7. Reentrant lock
A reentrant lock allows the thread that owns it to reacquire the same lock for nested calls. `synchronized` and `ReentrantLock` are reentrant. Reentrancy prevents a lock-owning method from self-deadlocking when it invokes another locked method. It does not remove deadlock between different locks.
**Mechanism / example:** Outer method locks, calls inner method that locks the same object, and inner releases one hold.
**Depth:** Junior: nested acquisition. Middle: explicit lock. Senior: fairness and interrupts.
**Pitfalls / follow-up:** Reentrancy can hide lock scope mistakes and should be paired with try/finally unlock.

## 8. Atomic classes
Atomic classes provide lock-free operations on single values using compare-and-swap or similar hardware primitives. `AtomicInteger`, `AtomicLong`, and `AtomicReference` support increments, updates, and compare operations. They are useful for counters and optimistic state changes. They do not make multi-variable transactions atomic.
**Mechanism / trade-off:** CAS avoids locks but may spin or retry under contention.
**Depth:** Junior: atomic increment. Middle: CAS loop. Senior: contention and ABA.
**Pitfalls / follow-up:** Do not implement a compound business transaction with separate atomics.

## 9. CAS
Compare-and-swap atomically compares an expected value with the current value and updates it only if they match. It returns whether the update won and allows retry on contention. CAS can implement lock-free counters and optimistic algorithms. It does not guarantee progress under severe contention.
**Mechanism / example:** Read value A, compute B, and CAS(A,B); retry if A changed.
**Depth:** Junior: compare and swap. Middle: loop. Senior: ABA and contention.
**Pitfalls / follow-up:** ABA issues require stamp or version for pointers and state.

## 10. AtomicInteger/Long
These classes expose atomic get, set, increment, update, and accumulate operations on one primitive-like value. They avoid locks for each update and are suitable for counters, sequences, and gauges. Their update method may retry under contention. They do not protect a multi-field invariant.
**Mechanism / trade-off:** `incrementAndGet` is atomic, but `get` + `set` is not an atomic compound operation.
**Depth:** Junior: counter. Middle: accumulate. Senior: contention.
**Pitfalls / follow-up:** An atomic counter is not a distributed counter or durable metric.

## 11. Atomic vs synchronized
Atomics are efficient for independent single-value operations and optimistic updates. Synchronized or explicit locks coordinate compound state and can simplify multi-variable invariants. Atomics may retry under contention, while locks may block and create latency or deadlock. The design should match the invariant scope.
**Mechanism / trade-off:** Atomic increment versus synchronized balance-and-status update.
**Depth:** Junior: choose. Middle: compound. Senior: lock-free progression.
**Pitfalls / follow-up:** Mixing separate atomics does not establish a transaction.

## 12. Thread Pool
A thread pool reuses workers and regulates task submission, queueing, and execution. It prevents unbounded thread creation and provides lifecycle and rejection control. Core size, maximum size, queue, and keep-alive policy must match workload. Blocking and CPU pools should usually be separate.
**Mechanism / trade-off:** Fixed pools bound workers; cached pools grow with demand.
**Depth:** Junior: reuse. Middle: queue and rejection. Senior: overload and backpressure.
**Pitfalls / follow-up:** An unbounded queue hides overload until memory is exhausted.

## 13. Pool types
Fixed pools maintain a bounded thread count, cached pools grow with demand, scheduled pools delay or repeat tasks, single-thread pools serialize work, and work-stealing pools support divide-and-conquer tasks. Virtual-thread executors support high concurrency for blocking I/O. The pool type determines queue, thread, and scheduling behavior.
**Mechanism / example:** Use scheduled pool for periodic jobs and fixed pool for bounded CPU work.
**Depth:** Junior: names. Middle: workload. Senior: starvation.
**Pitfalls / follow-up:** The wrong pool can block event loops or overprovision blocking tasks.

## 14. ExecutorService
`ExecutorService` owns task submission and worker lifecycle and returns `Future` results. It supports shutdown and common pool implementations. The application should configure rejection and wait for termination. It separates task code from thread ownership.
**Mechanism / trade-off:** `execute` has no result; `submit` returns a Future.
**Depth:** Junior: submit. Middle: shutdown. Senior: overload policy.
**Pitfalls / follow-up:** Forgetting shutdown can keep JVM resources or tests alive.

## 15. Fixed vs cached pool
A fixed pool has a stable number of workers and may queue excess tasks, while a cached pool creates threads on demand and reclaims idle ones. Fixed pools provide predictable resource use, and cached pools handle bursty short tasks. Neither is universally superior. Blocking duration and queue policy matter.
**Mechanism / trade-off:** Fixed pool bounds concurrency; cached pool bounds by task arrival but can create many threads.
**Depth:** Junior: bounded versus growing. Middle: I/O workload. Senior: virtual threads.
**Pitfalls / follow-up:** Cached pools can exhaust OS threads during slow I/O bursts.

## 16. ForkJoinPool
ForkJoinPool uses work stealing to balance divide-and-conquer tasks across worker threads. Workers share queues and steal work from busy peers. Parallel streams use the common pool by default. It is suited to CPU tasks that split and merge predictably.
**Mechanism / trade-off:** Splitting a task can improve CPU parallelism but excessive subtasks add overhead.
**Depth:** Junior: work stealing. Middle: parallel streams. Senior: blocking and saturation.
**Pitfalls / follow-up:** Do not block a ForkJoinPool with network I/O or nested pools unexpectedly.

## 17. Deadlock
Deadlock occurs when two or more threads wait cyclically for resources held by each other. It can involve locks, pool queues, or external resources. The system stops making progress even though no individual failure is obvious. Diagnosis requires thread dumps and lock-order analysis.
**Mechanism / example:** Thread A holds lock1 and waits for lock2, while B holds lock2 and waits for lock1.
**Depth:** Junior: cycle. Middle: prevention. Senior: lock graph.
**Pitfalls / follow-up:** Timeouts alone can recover from but not prevent deadlock.

## 18. Deadlock conditions
Deadlock requires mutual exclusion, hold and wait, no preemption, and circular wait in classic operating-system theory. Breaking any condition can prevent it. Consistent lock order and try-lock acquisition break circular wait or hold-and-wait behavior. Bounded retries and lock-free designs can reduce risk.
**Mechanism / trade-off:** Lock ordering is simple but requires global coordination.
**Depth:** Junior: four conditions. Middle: prevent. Senior: resources beyond locks.
**Pitfalls / follow-up:** Circular wait can occur across database transactions or pools too.

## 19. Prevent deadlock
Deadlock prevention uses consistent lock acquisition order, scoped short locks, try-lock with timeout, and immutable or lock-free designs. It should avoid holding one lock while waiting on another independent resource. Database lock ordering and transaction scope must be reviewed too. Thread dumps verify whether prevention is effective.
**Mechanism / example:** Always acquire account locks in ID order and release both in a finally block.
**Depth:** Junior: lock order. Middle: timeouts. Senior: distributed resources.
**Pitfalls / follow-up:** Releasing one lock but not both can create lost updates or inconsistent state.

## 20. Race condition
A race condition occurs when correctness depends on the timing or interleaving of operations. It can involve lost updates, stale visibility, or collection corruption. Protection may use locks, atomics, immutability, or task isolation. The failure is often intermittent and difficult to reproduce.
**Mechanism / example:** Two threads incrementing a shared variable can produce the wrong final value.
**Depth:** Junior: timing. Middle: synchronization. Senior: JMM and testing.
**Pitfalls / follow-up:** More threads can hide or expose races; stress tests are not proof of absence.

## 21. Avoid races
Races are avoided by protecting shared mutable state and making state updates atomic or immutable. Task-local state removes cross-thread sharing, while lock boundaries make compound updates safe. Thread-safe collections must not be assumed to make multi-step logic atomic. The invariant should be explicit.
**Mechanism / trade-off:** Use lock/atomic for shared mutable state, immutability for stable values.
**Depth:** Junior: synchronization. Middle: transaction scope. Senior: formal invariants.
**Pitfalls / follow-up:** ConcurrentCollection use does not replace application-level consistency checks.

## 22. Virtual threads
Virtual threads are JVM-managed lightweight threads intended for blocking I/O and high-concurrency synchronous code. They are inexpensive to create and can improve throughput for tasks that spend time waiting. They do not make CPU-bound work faster and do not remove downstream capacity limits. Java 21 provides virtual threads with the `Thread.ofVirtual()` API and executor support.
**Mechanism / trade-off:** Virtual threads mount onto carriers but unmount while blocking.
**Depth:** Junior: lightweight. Middle: I/O pool. Senior: pinning and observability.
**Pitfalls / follow-up:** Pinning or blocking native operations can limit expected concurrency gains.

## 23. Advantages
Virtual threads reduce memory and scheduling overhead for large numbers of waiting tasks and simplify synchronous code structure. They allow one request to remain a readable call chain instead of callbacks or reactive pipelines. They improve I/O concurrency but not CPU parallelism. Pools should still bound downstream concurrency.
**Mechanism / example:** One virtual thread per HTTP request can block while waiting for a database or API.
**Depth:** Junior: many threads. Middle: I/O. Senior: carrier pinning.
**Pitfalls / follow-up:** Virtual threads do not eliminate database pool or network capacity limits.

## 24. When virtual threads
Virtual threads are appropriate for I/O-bound workloads with many concurrent blocking operations. CPU-bound parallel loops should use platform worker threads sized to available processors. Virtual threads can still be pinned by synchronized native or monitor-heavy code in some JDK implementations. Load testing should verify actual carrier behavior and downstream limits.
**Mechanism / trade-off:** Prefer virtual threads for HTTP/JDBC waits; use bounded platform pools for CPU work.
**Depth:** Junior: I/O. Middle: benchmark. Senior: pinning and thread-local.
**Pitfalls / follow-up:** A virtual-thread pool is not a license to submit unlimited work.

## 25. Structured concurrency
Structured concurrency treats a group of subtasks as one scoped unit whose lifetime and cancellation follow the parent. A failure or cancellation propagates to siblings, and the parent does not exit before child tasks settle. It simplifies resource cleanup and error handling for concurrent fan-out. Java APIs vary in preview or finalized status by version.
**Mechanism / trade-off:** Fan-out tasks form a structured scope, reducing orphaned work.
**Depth:** Junior: scoped tasks. Middle: cancellation. Senior: preview APIs and boundaries.
**Pitfalls / follow-up:** Structured concurrency does not solve retry or downstream capacity by itself.

## 26. Thread vs Runnable
A `Thread` is a JVM execution context that owns scheduling and lifecycle, while `Runnable` is a task containing code to run. Modern code normally submits `Runnable` or `Callable` tasks to an executor rather than creating threads directly. Executors own worker lifecycle and resource limits. A Thread itself is not an application abstraction for bounded work.
**Mechanism / trade-off:** `Runnable.run` has no checked exception or result; `Callable.call` has both.
**Depth:** Junior: execution versus task. Middle: executors. Senior: virtual threads.
**Pitfalls / follow-up:** Starting unbounded Thread instances bypasses pool limits and shutdown.

## 27. Callable vs Future
`Callable` describes a task that returns a value or throws a checked exception. `Future` represents the result and completion state of that task. The executor submits the Callable and returns a Future. `CompletableFuture` extends this model with composition and callbacks.
**Mechanism / trade-off:** Callable is the work; Future is its eventual result handle.
**Depth:** Junior: result and checked exception. Middle: get/cancel. Senior: async composition.
**Pitfalls / follow-up:** `get` is blocking and checked `ExecutionException` wraps the task cause.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
