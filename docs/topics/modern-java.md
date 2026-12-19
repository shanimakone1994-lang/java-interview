# Modern Java

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

![Java 8, 17, and 21 feature roadmap](../../assets/diagrams/java-versions.svg)

## Java Version Overview

| Java 8 | Java 17 LTS | Java 21 LTS |
|---|---|---|
| Lambdas | Records | Virtual threads |
| Stream API | Sealed classes | Record patterns |
| `Optional` | Pattern matching for `instanceof` | Pattern matching for `switch` |
| `java.time` | Text blocks | Sequenced collections |
| Default methods | Modern GC support | Generational ZGC |
| Method references | Strong encapsulation | Structured concurrency preview |

## 1. What is a lambda expression?

A lambda is a compact implementation of a functional interface. It lets behavior be passed as data.

```java
List<String> names = List.of("Ana", "Bob");
names.stream().filter(name -> name.startsWith("A"));
```

## 2. What is a functional interface?

It has one abstract method. `Function`, `Predicate`, `Consumer`, and `Supplier` are common standard interfaces.

## 3. What is the difference between a stream and a collection?

A collection is a data source. A stream is a lazy pipeline for processing data, usually consumed once.

## 4. What is a record?

A record is a concise immutable data carrier that generates constructor, accessors, `equals`, `hashCode`, and `toString` for declared components.

```java
public record User(String id, String name) {}
```

## 5. What is pattern matching for `instanceof`?

It combines type checking and variable binding, reducing casts and accidental mismatches.

```java
if (value instanceof String text) {
    System.out.println(text.toUpperCase());
}
```

## 6. What are sealed classes?

A sealed hierarchy defines which classes may directly extend or implement it. It makes type sets explicit and helps exhaustive domain modeling.

## 7. What is `Optional` intended for?

Represent a result that may or may not exist. Use it for return values, not fields or method parameters in most APIs.

## 8. What are method references?

Method references are a shorthand for lambdas that invoke an existing method.

```java
names.forEach(System.out::println);
```

## 9. What is a module in Java?

A module declares packages it exports and dependencies it requires. Modules improve encapsulation and application composition, though many interviews focus on the module system basics.

## 10. What recent Java features matter for backend development?

Records, pattern matching, virtual threads, switch expressions, text blocks, and enhanced HTTP APIs improve modeling and concurrency. Production teams choose versions based on support and ecosystem compatibility rather than feature novelty alone.

**Follow-up:** Which modern feature would you use to simplify a DTO, and when would a regular class be better?

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
