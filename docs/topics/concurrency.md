# Java Concurrency

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. What is the difference between a process and a thread?

A process has its own address space and OS resources. Threads share a process's memory and resources but maintain independent execution stacks.

## 2. What does `synchronized` protect?

It guarantees mutual exclusion for a monitor and establishes visibility through synchronization order. A method lock uses the object's or class's monitor; a block may use a smaller lock scope.

## 3. What is `volatile` for?

`volatile` provides visibility and ordering for a field, but it does not make a compound operation atomic.

```java
volatile boolean stopRequested;
```

## 4. What is happens-before?

It is a formal ordering guarantee that visible writes become safely readable by another thread. Synchronization, `volatile`, `Thread.start()`, and `Thread.join()` create happens-before relationships.

## 5. What is a race condition?

A race occurs when correctness depends on the timing or interleaving of operations. Protect shared state or make it immutable/isolated.

## 6. What is a deadlock?

Two or more threads wait indefinitely for locks held by each other. Prevent it through consistent lock order, bounded waits, and lock-free or immutable designs.

## 7. What is a reentrant lock?

A thread that owns a lock may reacquire it without self-deadlocking. `ReentrantLock` is explicit and can support timed or interruptible acquisition.

## 8. What are atomic classes?

Atomic classes use lock-free compare-and-set hardware instructions for individual operations such as increment or update. They avoid some locking overhead but are not a replacement for multi-state transactions.

## 9. What is a thread pool?

A pool reuses worker threads for tasks. Configure core size, queue, maximum size, rejection policy, thread naming, and shutdown behavior for your workload.

## 10. What is `CompletableFuture`?

It represents a future value and supports transformation, composition, exception handling, and combining multiple asynchronous operations.

```java
CompletableFuture.supplyAsync(this::loadProfile)
    .thenApply(Profile::name)
    .exceptionally(error -> "unknown");
```

## 11. What are virtual threads?

Virtual threads are JVM-managed lightweight threads for high-concurrency, blocking I/O workloads. They reduce cost per blocked task, but CPU-bound work still needs controlled parallelism and thread-local data still matters.

## 12. How do you avoid thread starvation?

Use bounded pools, separate pools for blocking and CPU work, fair admission policies where appropriate, and backpressure from producers.

**Follow-up:** How would you safely implement an in-memory rate limiter for 50,000 concurrent requests?

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
