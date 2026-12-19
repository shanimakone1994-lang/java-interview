# Java Basics

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. How do JDK, JRE, and JVM differ?

- **JDK** is the development kit: compiler, debugger, tools, and runtime.
- **JRE** is the runtime environment concept: libraries and JVM components required to execute a Java application.
- **JVM** loads bytecode, manages memory, and performs runtime execution and optimization.

In modern Java distributions, JDKs include the runtime, so the JRE is mainly useful as a conceptual distinction.

## 2. Why is Java described as “write once, run anywhere”?

Java source compiles to platform-neutral bytecode. A platform-specific JVM interprets or JIT-compiles that bytecode. Portability still requires compatible Java APIs and native dependencies.

## 3. What is the difference between a primitive and a wrapper class?

Primitives such as `int` and `boolean` store values directly. Wrappers such as `Integer` and `Boolean` are objects, support collections and generics, and may be nullable.

```java
int value = 10;
Integer boxed = Integer.valueOf(value);
int unboxed = boxed.intValue();
```

## 4. What is Java string immutability, and why does it matter?

`String` objects cannot be changed after creation. Operations return new strings. Immutability improves hash stability and allows safe sharing. Use `StringBuilder` for repeated mutations.

## 5. What is the difference between `==` and `equals()`?

`==` compares primitive values or object references. `equals()` defines logical equality for an object and should be consistent with `hashCode()`.

## 6. Why is Java statically typed?

The compiler validates variable and expression types before execution. This catches many incorrect assignments early and enables IDE and JVM optimizations. Generics add compile-time type safety.

## 7. What are checked and unchecked exceptions?

Checked exceptions represent recoverable conditions and are part of method contracts. Unchecked exceptions normally indicate programming errors or failures that do not benefit from every call explicitly declaring them.

## 8. What is a class loader responsible for?

It locates, loads, and links classes or resources. Most applications use bootstrap, platform, and application class loaders. Custom loaders support plugins and isolated deployments, but they require careful delegation and lifecycle management.

## 9. Why is Java not a pure object-oriented language?

Java has primitive values and static methods, so everything is not represented strictly as objects. The language combines object-oriented features with practical primitive types.

## 10. What happens during compilation and execution?

Source code is parsed and compiled by `javac` into bytecode in `.class` files. The JVM loads classes, verifies and resolves bytecode, then interprets or JIT-compiles hot code to native instructions.

## Visual model

```mermaid
flowchart LR
    S[.java source] --> C[javac]
    C --> B[.class bytecode]
    B --> JVM
    JVM --> I[Interpreter]
    JVM --> J[JIT compiler]
```

**Follow-up:** How can JIT optimization change observed performance without changing language semantics?

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
