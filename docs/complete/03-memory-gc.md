# 03. Memory & Garbage Collection

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. Heap vs stack
The heap stores objects and arrays shared across threads and managed by garbage collection. Thread stacks store frames, primitive values, object references, and return information. Stack memory is scoped to method calls and reclaimed naturally on frame exit. Heap lifetime is determined by reachability and collector policy.
**Mechanism / trade-off:** Local primitives stay in frames; objects are heap-backed.
**Depth:** Junior: heap/stack. Middle: escape analysis. Senior: JVM internals.
**Pitfalls / follow-up:** A stack reference is not the object itself and may point into heap memory.

## 2. Heap contents
The heap contains Java objects, arrays, string storage, and collector-managed data regions. It may include young and old generations or region-based areas depending on collector. Heap usage includes live objects, dead objects awaiting collection, and collector metadata. Escape analysis can sometimes replace heap allocation with stack or scalar replacement.
**Mechanism / trade-off:** Generational or region collectors optimize lifecycle differences.
**Depth:** Junior: objects. Middle: generations. Senior: region GC.
**Pitfalls / follow-up:** Heap size alone does not indicate reachable versus garbage data.

## 3. Stack contents
Each thread stack contains method frames with local variables, operand values, return addresses, and object references. Frames are removed when methods return or unwind. Stack overflow can occur with deep recursion or insufficient stack size. Stack memory is thread-local and not scanned by heap garbage collection.
**Mechanism / example:** A method call pushes a frame; return pops it.
**Depth:** Junior: frames. Middle: overflow. Senior: virtual thread stacks.
**Pitfalls / follow-up:** Primitive arrays or objects are not fully stored in a stack frame.

## 4. Garbage Collection
Garbage Collection identifies unreachable objects and reclaims heap storage. Reachability begins from GC roots and traverses object references. Collectors differ in marking, evacuation, compaction, concurrency, and pause behavior. GC does not immediately collect every unreachable object.
**Mechanism / trade-off:** Mark/sweep/compact or region evacuation trades pause and throughput.
**Depth:** Junior: reclaim. Middle: generations. Senior: collector tuning.
**Pitfalls / follow-up:** GC cannot solve reachability leaks caused by retained root references.

## 5. GC candidate
A GC candidate is an object with no live path from a GC root. Strong reachability is the common rule for surviving collection. The object may remain temporarily because GC timing or collector state has not reclaimed it. Weak and soft reachability add nuanced rules.
**Mechanism / example:** An object referenced only by a thread-local frame or static map remains reachable.
**Depth:** Junior: unreachable. Middle: roots. Senior: reachability.
**Pitfalls / follow-up:** Unreachable does not mean memory is reclaimed immediately.

## 6. Memory leak
A Java memory leak is usually retention of unnecessary reachable objects, not missing `free()`. Static fields, caches, listeners, threads, and class loaders can keep objects alive. Heap growth and GC frequency reveal the symptom. Heap histograms and dumps identify retention roots.
**Mechanism / trade-off:** Reachable objects cannot be collected even if application no longer needs them.
**Depth:** Junior: retained. Middle: dumps. Senior: classloader.
**Pitfalls / follow-up:** High heap usage alone is not proof of a leak.

## 7. Leak causes
Unbounded caches, static references, listener registration, thread leaks, unclosed resources, and class-loader leaks are common. A queue or executor can retain completed tasks if it is not drained. Native memory and file descriptors can leak independently of heap. The root owner should be identified before fixing.
**Mechanism / example:** A static `Map<Session,Data>` never evicts session entries.
**Depth:** Junior: cache. Middle: histogram. Senior: native and loader.
**Pitfalls / follow-up:** GC will not collect an object reachable from a static or live thread.

## 8. GC generations
Generational GC divides heap by object lifetime: young, old, and sometimes region or metadata areas. Short-lived objects collect frequently in young generations, while long-lived objects move to old regions. Different collectors implement generations or regions differently. The model reduces scanning cost.
**Mechanism / trade-off:** Most objects die young, so frequent young collections are cheaper.
**Depth:** Junior: young/old. Middle: promotion. Senior: G1/ZGC.
**Pitfalls / follow-up:** Promotion and allocation are workload-dependent.

## 9. Young Generation
The Young Generation holds newly allocated objects and is divided into Eden and Survivor regions in generation-based collectors. Minor collections reclaim dead objects and promote survivors. Survivor policies control aging. It is optimized for short-lived objects.
**Mechanism / example:** Object in Eden survives GC and moves to Survivor, then Old after threshold.
**Depth:** Junior: Eden. Middle: survivor. Senior: allocation.
**Pitfalls / follow-up:** A high allocation rate can trigger minor GC and promotion pressure.

## 10. Old Generation
The Old Generation retains objects that survive young collections and are likely long-lived. Its collection cost is usually higher than young collection. Large objects or premature promotion can increase pressure. Collectors evacuate or compact old regions differently.
**Mechanism / trade-off:** Tenuring policy moves stable objects out of young regions.
**Depth:** Junior: long-lived. Middle: promotion. Senior: pause and fragmentation.
**Pitfalls / follow-up:** Not every GC pause is a full heap collection.

## 11. Metaspace
Metaspace stores class metadata outside the traditional Java heap in native memory on modern JVMs. It grows with loaded classes and is GC-managed for unused metadata. It is bounded by native memory and may require a `MaxMetaspaceSize`. Dynamic class loaders are a common leak source.
**Mechanism / trade-off:** Native metadata avoids fixed PermGen sizing but can still grow.
**Depth:** Junior: class metadata. Middle: MaxMetaspace. Senior: loader leak.
**Pitfalls / follow-up:** Metaspace OOM is different from heap OOM.

## 12. GC algorithms
Java offers serial, parallel, G1, ZGC, Shenandoah, and legacy collectors depending on JDK. Serial is simple, Parallel maximizes throughput, G1 balances pause and throughput, and ZGC/Shenandoah minimize pauses. Choice depends on heap size and latency. Defaults vary by JDK and environment.
**Mechanism / trade-off:** Pause, throughput, heap size, and CPU determine collector choice.
**Depth:** Junior: names. Middle: G1. Senior: workload tuning.
**Pitfalls / follow-up:** Collector flags are JDK-specific and should be tested.

## 13. G1 GC
G1 divides heap into regions and performs incremental evacuation while prioritizing reclaimable regions. It targets pause time and balances throughput. It is suitable for medium-to-large heaps and mixed workloads. Region size and allocation behavior affect performance.
**Mechanism / trade-off:** Pause target constrains collection, while reclaim efficiency drives evacuation.
**Depth:** Junior: region-based. Middle: pause. Senior: mixed GC.
**Pitfalls / follow-up:** G1 may use CPU concurrently and can still have full or evacuation pauses.

## 14. ZGC
ZGC is a concurrent low-pause collector designed for very large heaps. It performs marking, relocation, and compaction mostly concurrently using colored pointers and barriers. Pause times are largely independent of heap size. It trades CPU and memory overhead for low pauses.
**Mechanism / trade-off:** Concurrent work minimizes stop-the-world phases.
**Depth:** Junior: low pause. Middle: large heap. Senior: barriers and tuning.
**Pitfalls / follow-up:** ZGC availability and support vary by JDK platform and version.

## 15. Shenandoah
Shenandoah is a concurrent compacting collector that evacuates regions while application threads run. It aims to keep pauses low and independent of heap size. It uses forwarding pointers and barriers. CPU and memory overhead may differ from G1.
**Mechanism / trade-off:** Pause reduction versus concurrent CPU and memory cost.
**Depth:** Junior: low pause. Middle: concurrent. Senior: tuning.
**Pitfalls / follow-up:** Shenandoah availability depends on JDK distribution.

## 16. Stop-the-world
Stop-the-world is a phase in which application threads pause so GC can safely perform exclusive work. Duration varies by collector and operation. Concurrent collectors reduce pause but still need brief STW phases. Latency-sensitive systems should monitor pauses and allocation.
**Mechanism / trade-off:** Pauses trade for safety and metadata consistency.
**Depth:** Junior: pause. Middle: phases. Senior: pause targets.
**Pitfalls / follow-up:** GC logs distinguish application stop time from concurrent CPU work.

## 17. Low-pause collectors
ZGC and Shenandoah prioritize low pauses, and G1 provides configurable pause-target behavior. They reduce pause but may use more CPU or memory than throughput collectors. The correct choice depends on heap, tail latency, and throughput. Measure against production-like workload.
**Mechanism / trade-off:** Pause vs throughput vs memory.
**Depth:** Junior: names. Middle: G1. Senior: benchmark.
**Pitfalls / follow-up:** Low pause does not guarantee high throughput or no GC overhead.

## 18. -Xms/-Xmx
`-Xms` sets initial heap size and `-Xmx` sets maximum heap size. Fixed values can reduce resizing and make capacity predictable. Too large heap in constrained containers wastes memory, and too small heap increases GC pressure or OOM. Container-aware JVM settings should reflect limits.
**Mechanism / trade-off:** Initial size and max heap control growth and peak memory.
**Depth:** Junior: flags. Middle: container. Senior: sizing.
**Pitfalls / follow-up:** Heap plus metaspace, threads, native memory, and off-heap buffers all count against the container.

## 19. OutOfMemoryError
`OutOfMemoryError` means the JVM cannot satisfy memory allocation due to heap or native limits, or GC cannot make progress. It can occur in heap, metaspace, direct buffer, or native thread areas. Heap dump and GC logs identify the cause. Applications should fail fast or shed load rather than continue corruptly.
**Mechanism / trade-off:** Increase capacity only after identifying allocation and leak cause.
**Depth:** Junior: heap. Middle: OOM types. Senior: native.
**Pitfalls / follow-up:** Restarting hides but does not fix retention growth.

## 20. OOM types
Heap OOM means object allocation exceeds heap, Metaspace OOM means class metadata cannot grow, native thread OOM means OS/JVM thread resources fail, and direct buffer OOM concerns off-heap memory. Each requires different diagnostics. GC logs or heap dumps may not show native thread or direct buffer issues. Container and OS limits matter.
**Mechanism / trade-off:** Heap vs native failure needs different tools.
**Depth:** Junior: types. Middle: direct. Senior: native memory.
**Pitfalls / follow-up:** `OutOfMemoryError: unable to create native thread` is often process or OS limit issue.

## 21. Detect memory leak
Detect a leak by tracking heap growth, GC patterns, live object counts, and class histograms over steady workloads. Heap dumps compare dominator trees and retained sizes. GC logs show promotion and pressure. A leak is typically a retained object graph from a live root.
**Mechanism / trade-off:** Test load plus heap trend is better than a single snapshot.
**Depth:** Junior: growth. Middle: dumps. Senior: flight recorder.
**Pitfalls / follow-up:** Cache growth alone may be intentional rather than a leak.

## 22. Memory tools
Useful tools include `jcmd`, `jmap`, `jstat`, JFR, VisualVM, async-profiler, and Eclipse MAT. `jstat` tracks GC and heap, JFR records runtime events, and MAT analyzes heap dump dominators. Choose live telemetry for trends and dumps for object ownership. Production commands should minimize process impact.
**Mechanism / example:** `jcmd <pid> GC.heap_dump <file>` captures heap.
**Depth:** Junior: tools. Middle: choose. Senior: continuous.
**Pitfalls / follow-up:** Heap dumps can be very large and sensitive.

## 23. Heap dump
A heap dump is a snapshot of heap objects, references, and GC roots as visible at capture time. It helps find retained objects and dominator graphs. A live dump may require pause or process impact. It can contain secrets and PII.
**Mechanism / trade-off:** Retained size identifies owners; shallow size identifies object itself.
**Depth:** Junior: snapshot. Middle: dominator. Senior: leak chain.
**Pitfalls / follow-up:** Analyze with representative workload and multiple dumps if possible.

## 24. Get heap dump
Use `jcmd <pid> GC.heap_dump <path>`, JMX tooling, or `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=...`. Kubernetes can invoke jcmd or sidecar tooling. Set disk and permissions safely. Dump size and privacy should be considered.
**Mechanism / trade-off:** On-OOM dump is automatic; explicit dump needs process access.
**Depth:** Junior: jcmd. Middle: JVM flag. Senior: security.
**Pitfalls / follow-up:** A heap dump capture may pause or significantly impact the JVM.

## 25. GC roots
GC roots are references from which reachability analysis begins. They include thread stacks, static fields, JNI references, JIT/JVM roots, and active system structures. An object reachable from any root is live. Root sources are important in leak chain analysis.
**Mechanism / example:** A static cache field is a root that retains every cache value.
**Depth:** Junior: examples. Middle: reachability. Senior: JNI.
**Pitfalls / follow-up:** A local variable can remain a root only while its frame or scope is live.

## 26. Reachability
Strongly reachable objects survive, while soft, weak, and phantom reachability describe special reference semantics for caches and cleanup. The GC decides based on reachability and collector policy. A weak key can be cleared when no stronger reference remains. Reachability is a graph property, not just reference count.
**Mechanism / trade-off:** Soft is memory-sensitive; weak is GC-eligible; phantom is post-finalization cleanup.
**Depth:** Junior: strong. Middle: weak. Senior: cleaners.
**Pitfalls / follow-up:** Finalization is deprecated and unreliable for resource cleanup.

## 27. Invoke GC
`System.gc()` requests collection but does not guarantee immediate or full collection. Diagnostic tools can request it or use JVM flags for explicit full GC behavior. Explicit calls can increase pause and override lifecycle goals. Modern application code should rely on the collector.
**Mechanism / trade-off:** Request versus guarantee.
**Depth:** Junior: request. Middle: JVM flag. Senior: diagnosis.
**Pitfalls / follow-up:** Calling GC repeatedly does not fix memory leaks.

## 28. Avoid System.gc
Avoid `System.gc()` because it can trigger costly full collections and pause tail-latency-sensitive traffic. It also may be disabled or ignored by JVM policy. A legitimate runtime tool may request dumps rather than GC. GC tuning should address allocation and retention.
**Mechanism / trade-off:** Let collector manage memory based on heap and pause policy.
**Depth:** Junior: pause. Middle: diagnostics. Senior: tuning.
**Pitfalls / follow-up:** Disabling explicit GC can hide OOM; it does not replace monitoring.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
