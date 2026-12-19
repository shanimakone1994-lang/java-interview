# Java Memory: A Practical Guide

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

This guide explains where a Java process uses memory, how the JVM reclaims objects, why memory leaks can still happen in a garbage-collected language, and how to investigate rising memory use. It is a practical companion to the [JVM & GC quick guide](jvm-memory.md) and the [28 Memory & GC interview questions](../complete/03-memory-gc.md).

![JVM memory areas](../../assets/diagrams/jvm-memory.svg)

## 1. First distinction: heap is not all process memory

A Java process uses several kinds of memory. `-Xmx` limits the Java heap; it does **not** cap the whole process. Native libraries, thread stacks, class metadata, JIT code, direct buffers, GC structures, and other runtime allocations contribute to resident memory too.

| Area | What it is for | Common symptom when constrained |
|---|---|---|
| Java heap | Objects and arrays | `Java heap space` |
| Thread stacks | Per-thread call frames and local data | `StackOverflowError`, or native-thread creation failure when process resources are exhausted |
| Metaspace | Class metadata, allocated in native memory | `Metaspace` |
| Direct/native memory | Direct byte buffers, JNI and native libraries, JVM internals | Direct-buffer OOM, native allocation failure, or high process RSS |
| Code cache | JIT-compiled machine code | Code-cache warnings or compilation becoming restricted |

**Mental model:** heap usage answers “how much object memory is in use?” Process RSS answers “how much physical memory does the operating system attribute to this process?” They are related, but they are not the same measurement.

## 2. Heap, stack, and object references

The **heap** is shared by threads and stores objects and arrays. Each Java thread has its own **stack**, made of frames for active method calls. A frame holds such things as local values and references. When a method returns, its frame is popped; an object referenced from that frame can be collected only if no other live reference reaches it.

```java
void greet() {
    Person person = new Person("Ava"); // local reference; object is normally on the heap
    System.out.println(person.name());
} // frame ends; if nothing else refers to the object, it becomes eligible for GC
```

This is a useful conceptual model, not a promise about physical placement: the JIT may optimize allocations using escape analysis and scalar replacement. Do not rely on an object being physically allocated on the stack.

Deep recursion can exhaust a thread's stack and cause `StackOverflowError`. Having too many platform threads can consume substantial native memory because every thread needs runtime and stack resources. Virtual threads (Java 21) make large numbers of waiting tasks more practical, but they do not make heap objects, CPU, sockets, or downstream capacity unlimited.

## 3. How garbage collection decides what can go

The collector starts from **GC roots**—for example, live thread state, static fields, and JNI references—and traces references. An object with a live path from a root is reachable and cannot be reclaimed. An unreachable object is eligible for collection, but collection is not guaranteed to happen immediately.

Many collectors optimize for the observation that short-lived objects are common. Generational collectors collect young objects frequently and handle long-lived objects differently. G1 uses heap regions; other collectors use different strategies. The details vary, but the key application-level rule is the same: **GC can reclaim unreachable objects; it cannot know that a reachable object is no longer useful to your application.**

```text
GC roots (live thread, static field, JNI, ...)
                    |
                    v
        application object graph
          /                 \
   still reachable      no live path
   remains live         eligible for GC
```

An explicit `System.gc()` call is only a request and is usually not an application-level memory-management solution.

## 4. A memory leak without manual allocation

In Java, a common leak is an object that remains reachable even though the application no longer needs it. Typical retaining paths include unbounded caches, static collections, forgotten listeners, `ThreadLocal` values on pooled threads, queues that grow faster than consumers, and class loaders retained by long-lived references.

For example, this map grows forever if entries are never removed:

```java
private static final Map<String, byte[]> CACHE = new HashMap<>();

void remember(String key, byte[] payload) {
    CACHE.put(key, payload);
}
```

The fix depends on the intended lifetime: impose a size or time limit, remove entries when their owner is done, use an appropriate cache policy, or avoid storing the data. A weak reference is not a universal cache fix; it changes lifetime semantics and should be used only when those semantics fit.

Other resource problems are not ordinary heap leaks. Close files, sockets, and other `AutoCloseable` resources deterministically:

```java
try (var input = Files.newInputStream(path)) {
    return input.readAllBytes();
}
```

This prevents a resource leak; it does not directly free Java heap objects. Garbage collection is not a replacement for closing resources.

## 5. Recognize the failure before changing heap size

| Error or symptom | Likely area | Useful first checks |
|---|---|---|
| `OutOfMemoryError: Java heap space` | Heap cannot satisfy allocation | Heap trend, GC logs, class histogram, heap dump and retaining paths |
| `OutOfMemoryError: GC overhead limit exceeded` | GC spends a great deal of time recovering little heap | Live-set size, allocation rate, leak/retention, workload and heap sizing |
| `OutOfMemoryError: Metaspace` | Class metadata/native memory | Loaded-class growth, dynamic class loaders, metaspace limits |
| `OutOfMemoryError: unable to create native thread` | OS/process thread or memory limits | Thread count, stack configuration, container/OS limits, thread lifecycle |
| Direct-buffer allocation failure | Direct/off-heap buffers | Buffer ownership, release/lifetime, direct-memory limit and process RSS |
| `StackOverflowError` | One thread's call stack | Recursion depth, cyclic calls, stack trace; fix termination or call depth |
| Rising RSS while heap is stable | Native/process memory or committed pages | Thread count, direct buffers, native libraries, NMT/JFR and container metrics |

Increasing `-Xmx` can help when a healthy live set simply needs more capacity and the machine/container has room. It can worsen the incident when the actual cause is unbounded retention or when it leaves too little native memory for the process.

## 6. A practical investigation workflow

1. **Check the scope and trend.** Compare heap used/committed/max, process RSS, container memory, GC pauses, allocation rate, thread count, and request volume over time. One isolated high-water mark is not enough to prove a leak.
2. **Confirm which memory area is failing.** Read the exact error, JVM version and flags, container limit, GC logs, and application metrics. Heap dumps alone cannot explain every native-memory issue.
3. **Look for a growing live set.** Compare class histograms or heap dumps captured under comparable workload. In a heap analyzer, inspect dominators and paths to GC roots; identify the owner retaining the objects.
4. **For native growth, investigate native consumers.** Thread growth and direct buffers are common causes. Native Memory Tracking (NMT) can provide JVM-native allocation categories if it was enabled at startup. Also inspect native libraries and OS/container limits.
5. **Fix the ownership or capacity issue.** Bound caches and queues, clean up registrations and `ThreadLocal`s, close resources, reduce unnecessary allocation, or size the heap/process appropriately.
6. **Verify under representative load.** Confirm the live-set trend stabilizes, GC behavior is acceptable, and RSS stays within the deployment limit. Keep dumps and recordings protected: they can contain credentials, personal data, and other sensitive values.

### Useful diagnostic commands

Run diagnostics against a process you are authorized to inspect. Replace `<pid>` and paths with the actual process ID and a protected location. Some commands can pause the application or produce large, sensitive files; use them deliberately, especially in production.

```text
jcmd <pid> GC.heap_info
jcmd <pid> GC.class_histogram
jcmd <pid> GC.heap_dump /protected/path/heap.hprof
jcmd <pid> JFR.start name=memory settings=profile duration=5m filename=/protected/path/memory.jfr
```

- `GC.heap_info` gives a heap summary; it is not a complete process-memory report.
- A class histogram helps spot classes with unexpectedly high instance counts. A live histogram may trigger GC depending on JVM/version and options.
- A heap dump enables retained-object analysis but can be large and disruptive. Secure and delete it according to your data-handling rules.
- Java Flight Recorder (JFR) can reveal allocation and GC behavior over time. Use supported settings and review recording overhead for the target workload.
- NMT must be enabled when starting the JVM, for example with `-XX:NativeMemoryTracking=summary`; it cannot reconstruct a complete history retroactively. Inspect with `jcmd <pid> VM.native_memory summary` when available.

Prefer low-impact metrics and recordings first. A heap dump is a targeted diagnostic, not a routine health check.

## 7. Memory-related changes across Java 8, 17, and 21

These releases did not change Java's basic reachability rule. The practical differences are JVM memory implementation, collector availability/defaults, and thread model.

| Release | Memory / GC point to know |
|---|---|
| Java 8 | PermGen was removed; class metadata moved to native-memory Metaspace. G1 was available, while CMS was also commonly used. |
| Java 17 | G1 is the default collector in standard HotSpot server configurations. ZGC is production-ready and non-generational in this release; collector availability can vary by distribution. |
| Java 21 | Virtual threads are a standard feature and can reduce the cost of very many waiting tasks; still monitor heap and native/process memory. Generational ZGC is available as an experimental option in this release, so verify support and flags for the exact JDK build before using it. |

Collector defaults and support can differ across JDK vendors, platforms, and later updates. Check the target runtime's documentation and test the actual application rather than copying tuning flags from another Java version. For the broader language and platform comparison, see [Java 8, 17 & 21 Features](java-versions-8-17-21.md).

## 8. Interview-ready summary

> Java objects and arrays generally live in a shared, garbage-collected heap, while each thread has its own stack of call frames. The collector traces references from GC roots and reclaims objects that are unreachable. A Java memory leak is often unnecessary data that remains reachable—for example, through an unbounded cache. Heap is only one part of process memory, so diagnose the exact failure area using trends, GC/JFR data, histograms, dumps, and native-memory evidence before changing heap limits.

## Related guides

- [JVM & GC quick guide](jvm-memory.md)
- [Complete Memory & GC interview questions](../complete/03-memory-gc.md)
- [Java 8, 17 & 21 Features](java-versions-8-17-21.md)
- [Java backend architecture diagram](../../assets/diagrams/java-backend-architecture.svg)

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
