# 12. String

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. String Pool
The Java String pool is a JVM-managed cache of canonical String values that can be reused for literals and explicit interning. It reduces duplicate storage for repeated compile-time literals and can make identity comparison appear equal. Identity reuse is not a guarantee for every newly constructed string. Application code should use `equals` and hash behavior rather than pool assumptions.
**Mechanism / trade-off:** Literals may be interned, and `intern()` explicitly requests canonical storage. Interning too many runtime values retains memory.
**Depth:** Junior: literals reuse. Middle: `intern` behavior. Senior: heap and memory profiling.
**Pitfalls / follow-up:** `==` is unsafe for semantic text comparison.

## 2. Literal vs new
A literal may refer to a pooled canonical String, while `new String(text)` creates a distinct object that must still be internally optimized by the JVM. The text is equal in both cases, but object identity differs. `intern()` can return the canonical pooled instance for an explicitly constructed value. Identity should never replace content equality.
**Mechanism / example:** `"a" == "a"` may be true, but `new String("a") == "a"` is normally false.
**Depth:** Junior: `new` creates object. Middle: `intern`. Senior: object-identity semantics.
**Pitfalls / follow-up:** Implementation details and JIT may change identity optimization, not `equals` behavior.

## 3. When intern
`intern()` is useful for intentional canonicalization of a bounded set of repeated values, but it should not be used on unbounded request or user data. The pool retains values, and lookup cost can become a concern without a clear memory benefit. Caches or maps provide more controllable ownership and eviction. Modern JVMs have improved pool storage but not safe automatic canonicalization.
**Mechanism / trade-off:** Interning may reduce duplicate value storage in a small static domain, but unbounded interning creates retained heap.
**Depth:** Junior: explicit canonical. Middle: bounded use. Senior: GC and heap profiling.
**Pitfalls / follow-up:** Do not intern request IDs or secrets.

## 4. Why immutable
String immutability prevents the text represented by an object from changing after construction. It allows safe sharing, stable hash codes, secure use in class loaders and URLs, and simpler concurrent access. Operations return new String objects instead of mutating originals. It is a core Java value-semantics decision.
**Mechanism / example:** `concat` and `substring` return text values without changing the source string.
**Depth:** Junior: cannot mutate. Middle: sharing/caching. Senior: JVM optimization.
**Pitfalls / follow-up:** Immutability does not eliminate allocation or make every string operation free.

## 5. StringBuilder vs StringBuffer
`StringBuilder` provides unsynchronized mutable character building and is the default for a local transformation. `StringBuffer` adds synchronized methods and is retained for legacy thread-safe mutation. The synchronization in `StringBuffer` makes it slower for the common single-thread case. String concatenation inside a loop should generally use `StringBuilder`.
**Mechanism / trade-off:** Builder is faster for one thread; buffer serializes method calls across threads.
**Depth:** Junior: builder versus buffer. Middle: synchronization. Senior: thread confinement.
**Pitfalls / follow-up:** Synchronizing each method does not make a shared buffer’s multi-step algorithm an atomic operation.

## 6. Why StringBuffer slower
Every `StringBuffer` mutation method can acquire synchronization, even when only one thread uses the buffer. Lock acquisition and memory barriers add overhead to append, insert, delete, and toString operations. `StringBuilder` omits those locks for thread-confined use. The speed difference is therefore largely synchronization, not character-storage implementation.
**Mechanism / example:** Use `StringBuilder` for a local JSON or log line.
**Depth:** Junior: synchronized. Middle: overhead. Senior: lock-free thread boundaries.
**Pitfalls / follow-up:** StringBuffer is not a general inter-thread shared-state primitive.

## 7. `+` concatenation
Java's `+` operator on Strings creates concatenated text and the compiler may translate a sequence into optimized `StringBuilder` or `StringConcatFactory` operations. Simple expressions are concise and efficient, while repeated concatenation in a loop should use a builder. Constant expression folding also reduces runtime work. The compiler does not turn every dynamic expression into an obvious `StringBuilder` in source bytecode.
**Mechanism / trade-off:** One expression uses few allocations; a loop repeatedly creating larger strings can be quadratic.
**Depth:** Junior: use builder in loops. Middle: compiler forms. Senior: JIT and generated call sites.
**Pitfalls / follow-up:** `null + text` uses a textual `null` representation but is rarely a good API choice.

## 8. Compiler optimization
Constant String expressions can be folded at compile time and share a constant pool value. Variable expressions may compile to dynamic concatenation call sites that use a builder-like strategy or `invokedynamic`. Runtime JIT can further optimize formatting and append patterns. Source readability should not be replaced by assumed micro-optimization.
**Mechanism / example:** `"A" + "B"` can become constant `"AB"`.
**Depth:** Junior: constant folding. Middle: dynamic concat. Senior: JIT evolution.
**Pitfalls / follow-up:** Relying on current bytecode optimization is less portable than clear builder use in loops.

## 9. == on Strings
`==` compares primitive values or object references, not the text inside String objects. Two String objects with identical characters may have different identities. The pool can make two literal references identical, but that is not a comparison contract. Strings should be compared by `equals` or `contentEquals` as appropriate.
**Mechanism / example:** `new String("x").equals("x")` is true; `==` is not guaranteed.
**Depth:** Junior: content versus identity. Middle: pool exception. Senior: canonicalization APIs.
**Pitfalls / follow-up:** Interning an object is not a substitute for `equals`.

## 10. == vs equals
`==` compares references for objects and values for primitives, while `equals` defines content semantics for String and other classes. String `equals` compares character sequences and can include UTF-16 storage differences abstractly. `equalsIgnoreCase` is useful but locale and Unicode semantics require care. Hash collections must use compatible equals/hashCode implementations.
**Mechanism / trade-off:** Use `Objects.equals(a,b)` for nullable content checks.
**Depth:** Junior: equals for text. Middle: ignoreCase. Senior: Unicode normalization.
**Pitfalls / follow-up:** Case-insensitive comparison is locale-sensitive and not the same as normalization.

## 11. Pool memory area
The String pool is an internal heap structure in modern JVM implementations, although older explanations often connect it to a separate permanent-generation area. The pool participates in GC and class/lifetime behavior. It may share storage and contain canonical values. Its exact memory layout is implementation detail rather than an API contract.
**Mechanism / trade-off:** Interned strings can be reclaimed when no longer strongly reachable in modern implementations.
**Depth:** Junior: heap pool. Middle: modern JVM. Senior: heap profiling.
**Pitfalls / follow-up:** Do not say `intern` always places every string in Permanent Generation in modern Java.

## 12. Pool OOM
An uncontrolled pool or intern cache can contribute to heap pressure by retaining large strings or unique request values. Modern pool implementations reclaim unreachable interned strings, but profiling is still required for large workloads. Unbounded use of `intern` can turn every request into pool memory. Application caches with bounded eviction are usually safer.
**Mechanism / trade-off:** Retained canonical values trade lookup for heap lifetime.
**Depth:** Junior: memory risk. Middle: bounded cache. Senior: GC and histogram.
**Pitfalls / follow-up:** No pool setting replaces application size limits and eviction.

## 13. substring
`substring` returns a String segment and should be treated as a value, not a view tied to a mutable source. Modern Java implementations do not generally retain the entire original character array solely to represent a short substring. Post-Java 7 behavior avoids the historical memory-retention bug. It still allocates according to implementation and should be used selectively.
**Mechanism / example:** `text.substring(5, 10)` extracts characters `[5,10)`.
**Depth:** Junior: extract text. Middle: index and allocation. Senior: memory retention history.
**Pitfalls / follow-up:** The end index is exclusive and out-of-range indices throw `IndexOutOfBoundsException`.

## 14. Java 7 substring change
Java 7 changed the substring implementation to avoid keeping a small substring backed by an entire large character array. Earlier implementations could retain the source's backing array and therefore more memory than the visible text required. Modern compact strings and arrays further separate storage implementation from the API. The conceptual rule remains that substring creates a text value.
**Mechanism / trade-off:** Copying or independent storage may allocate more but avoids retaining unrelated source data.
**Depth:** Junior: historical change. Middle: memory. Senior: implementation evolution.
**Pitfalls / follow-up:** Do not claim every substring allocates a copy under every JVM optimization.

## 15. split
`split(regex, limit)` divides text using a regular expression and has overload behavior for trailing empty values. The default overload retains behavior controlled by `limit`, and regex anchors and escaping can affect results. It is convenient but may allocate an array and is not suitable for every delimiter parser. `Pattern` reuse improves performance for repeated splits.
**Mechanism / example:** `"a,,b".split(",")` has implementation-specific trailing-empty behavior.
**Depth:** Junior: regex split. Middle: limit. Senior: compiled patterns and parsing.
**Pitfalls / follow-up:** `split(".")` is regex interpretation and will split every character unless escaped.

## 16. replace vs replaceAll
`replace(CharSequence, CharSequence)` treats text literally, while `replaceAll(regex,replacement)` interprets a regex pattern and replacement syntax. `replaceFirst` is also regex-based. Literal replacement is safer for user input and avoids escaping. Regex replacement is useful for pattern substitutions but requires escaping and back-reference care.
**Mechanism / example:** `s.replace(".", "-")` changes dots; `replaceAll("\\.", "-")` is equivalent through regex.
**Depth:** Junior: literal versus regex. Middle: replacement syntax. Senior: matcher and Unicode.
**Pitfalls / follow-up:** `$` and `\` in regex replacements have special meaning.

## 17. String encoding
Encoding converts characters to bytes according to a Charset, and decoding converts bytes back into characters. `UTF-8` is portable for text but UTF-16 or platform defaults can alter storage and round-trip behavior. Invalid byte sequences need a policy such as reject or replacement. Character count is not the same as byte length.
**Mechanism / trade-off:** Explicit `StandardCharsets.UTF_8` avoids platform defaults.
**Depth:** Junior: charset. Middle: malformed bytes. Senior: protocols and Unicode.
**Pitfalls / follow-up:** `new String(bytes)` and `getBytes()` are unsafe without explicit charset.

## 18. String to bytes and back
Convert `String` to bytes with `getBytes(StandardCharsets.UTF_8)` and back with `new String(bytes, StandardCharsets.UTF_8)`. This preserves text for valid UTF-8 and avoids platform encoding. If the protocol specifies a charset, use that charset rather than UTF-8 as a convenience. Byte truncation or replacement can change content.
**Mechanism / trade-off:** Encoding changes characters to a specific byte sequence, while decoding applies the same sequence with validation.
**Depth:** Junior: explicit charset. Middle: wire format. Senior: malformed input.
**Pitfalls / follow-up:** A round trip can fail if the sender and receiver use different charsets.

## 19. Compact strings
Java 9's compact strings use Latin-1 storage for strings containing only supported one-byte characters and UTF-16 otherwise. This reduces heap memory for ASCII-heavy workloads. It is an implementation optimization and not visible in String API behavior. It depends on JVM support and class version.
**Mechanism / trade-off:** Compact storage saves array memory but does not eliminate object overhead.
**Depth:** Junior: 1- or 2-byte. Middle: memory. Senior: heap profiling.
**Pitfalls / follow-up:** Character encoding semantics are not identical to compact backing storage.

## 20. String memory
String memory depends on object header, backing char or byte array, array header, and compression or compact storage. JDK and heap options can alter the estimate. Large strings also influence GC and message serialization. Profilers and heap histograms are better than a fixed rule.
**Mechanism / trade-off:** Many references share a backing array less than in older versions, but repeated text still consumes objects.
**Depth:** Junior: content overhead. Middle: array/object. Senior: heap tooling.
**Pitfalls / follow-up:** Counting only characters ignores object and array overhead.

## 21. Reflection on String
String internals should not be changed through reflection because Java immutability is an API and JVM assumption. Reflection bypasses normal access and differs across JDK implementations. It can corrupt shared literals or cache values. The supported approach is to create a new String or mutable builder.
**Mechanism / trade-off:** Use a builder or String replacement function instead of field mutation.
**Depth:** Junior: unsupported. Middle: security. Senior: JDK internals.
**Pitfalls / follow-up:** `--add-opens` does not make reflection mutation safe.

## 22. String deduplication
G1 String deduplication identifies identical string backing data and allows equal strings to share underlying character or byte arrays. It reduces heap memory for many duplicate text values but adds GC processing and copying. It is useful for large heap, high duplicate-text workloads but should be measured. It is not a replacement for bounded caches or application canonicalization.
**Mechanism / trade-off:** It shares backing arrays without changing String equality or content.
**Depth:** Junior: G1 optimization. Middle: enable/measure. Senior: heap workload analysis.
**Pitfalls / follow-up:** Turning it on without a memory problem can add GC overhead.

## 23. Comparable and CharSequence
`String` implements `Comparable<String>` and `CharSequence`, allowing natural lexicographic ordering and generic character-based APIs. `CharSequence` includes String, StringBuilder, and StringBuffer as text sources. Comparability is useful for sorting and range operations, while CharSequence supports parsing or formatting without forcing String creation.
**Mechanism / example:** `Comparator.naturalOrder()` can sort String values; `CharSequence` accepts several implementations.
**Depth:** Junior: interfaces. Middle: sorting. Senior: Unicode ordering.
**Pitfalls / follow-up:** Lexicographic String order is UTF-16 code-unit ordering and may not match locale or human collation.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
