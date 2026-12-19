# JVM and Garbage Collection

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. What is stored in the JVM heap?

The heap stores Java objects and arrays. It is divided by garbage collectors into generations or regions depending on the implementation. Objects are usually allocated on the heap unless escape analysis enables optimized stack or scalar replacement.

## 2. What belongs on the stack?

Each thread has a stack containing frames, local variables, operand values, and return information. Stack memory is scoped to method execution and is reclaimed when a frame exits.

## Visual model

![JVM memory area overview](../../assets/diagrams/jvm-memory.svg)

## 3. What is a garbage collector root?

A GC root is a reference from which reachability analysis begins. Examples include active thread stacks, static fields, JNI references, and JVM-specific roots.

## 4. What makes an object unreachable?

It has no live reference path from a GC root. Reachability alone does not guarantee immediate collection; the collector decides when to reclaim memory.

## 5. What is escape analysis?

Escape analysis determines whether an object's lifetime remains within a known scope. If it cannot escape, JIT may allocate it as stack data or eliminate allocation-dependent code.

## 6. How does generational GC work?

Objects begin in young regions and move to old regions after surviving collections. It is based on the observation that many objects are short-lived, allowing frequent short collections over young regions.

## 7. What is G1 GC?

G1 divides heap memory into regions and collects regions with low live-object cost and high reclaim potential. It supports pause-target configuration and predictable evacuation behavior.

## 8. When would ZGC or Shenandoah be relevant?

These collectors minimize pause time through concurrent marking and compaction work. They are useful for large heaps and latency-sensitive systems, but throughput and resource trade-offs still matter.

## 9. What is stop-the-world?

A phase in which application threads stop so the JVM can perform work safely. Different collectors reduce or move this work differently, but some pause remains.

## 10. What can cause a memory leak in Java?

Common causes include unbounded caches, static references, listeners not removed, thread pools retaining tasks, class-loader leaks, and resources kept open. Java leaks are often retention leaks rather than missing `free()` calls.

**Follow-up:** How would you diagnose rising heap, frequent GC, or an eventual `OutOfMemoryError` in production?

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
