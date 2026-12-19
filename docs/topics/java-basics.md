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

## More Core Java fundamentals

The following revision notes add practical topics from the supplied Core Java reference. They are grouped by concept rather than copied as a second, repetitive question catalog.

### Program entry point and arguments

The conventional application entry point is `public static void main(String[] args)`. Java permits other overloaded `main` methods, but the traditional launcher selects the recognized entry-point signature; an overload does not replace it. The launcher supplies command-line arguments as strings; validate the count and parse values before using them. Quoting and argument splitting are performed by the shell or launcher environment, so an argument containing spaces should be quoted appropriately for that environment.

```java
public class Sum {
    public static void main(String[] args) {
        if (args.length != 2) {
            System.err.println("Usage: Sum <integer> <integer>");
            return;
        }

        try {
            int left = Integer.parseInt(args[0]);
            int right = Integer.parseInt(args[1]);
            System.out.println(Math.addExact(left, right));
        } catch (NumberFormatException | ArithmeticException ex) {
            System.err.println("Provide two valid integers whose sum fits in int.");
        }
    }
}
```

Use command-line arguments for values known at launch and `Scanner` or another input API for interactive input. `Scanner.next()` reads a token, while `nextLine()` reads the rest of a line; after token-based numeric reads, consume the pending line separator before expecting a full line. For high-volume input, `BufferedReader` is often more efficient, but parsing and validation are then explicit. Closing a `Scanner` wrapping `System.in` also closes that input stream, so manage its lifetime at the application boundary.

### Identifiers, variables, and scope

Java identifiers are case-sensitive and cannot be reserved keywords. Use readable conventions: `UpperCamelCase` for types, `lowerCamelCase` for methods and variables, `UPPER_SNAKE_CASE` for constants, and lowercase package names. Although `$` and `_` can appear in identifiers, avoid them in ordinary names; a single underscore is not a valid identifier in modern Java.

Local variables and parameters are scoped to their method or block and must be definitely assigned before use. Instance fields belong to objects; static fields belong to the class/runtime lifecycle. Do not rely on simplified “stack versus heap” descriptions as a language guarantee: the JVM may optimize storage, while the Java language specifies lifetime, scope, and visibility behavior. `static` also does not make mutable state thread-safe.

`this` refers to the current object in an instance context and is commonly used to disambiguate a field from a parameter. A local variable or parameter can shadow a field. A `final` reference cannot be reassigned, but the object it references may still be mutable. `var` (Java 10+) is local-variable type inference, not dynamic typing; the inferred type remains fixed and `var` cannot replace a field or method parameter type.

### Primitive values, wrappers, and numeric safety

Java has eight primitive types: `byte`, `short`, `int`, `long`, `float`, `double`, `char`, and `boolean`. Wrapper types such as `Integer` and `Boolean` are objects and can be used with generics; unboxing a null wrapper throws `NullPointerException`. Integer arithmetic can overflow silently, while floating-point values are approximate. Use `BigDecimal` or integer minor units for exact monetary calculations, and compare floating-point values using a domain-appropriate tolerance.

`char` represents one UTF-16 code unit, not necessarily a complete Unicode code point; some characters require a surrogate pair. Prefer code-point-aware APIs when processing arbitrary Unicode text. Compare wrapper values by value methods such as `equals`, not `==`, because caching and identity are not a value-comparison contract.

### Operators and control flow

`&&` and `||` short-circuit: the right operand is skipped when the result is already determined. `&` and `|` on booleans evaluate both operands and also have bitwise meanings for integral values. Avoid side effects in conditions. For integral division, the fractional part is discarded; integer division by zero throws, while floating-point division follows IEEE 754 behavior. Parentheses improve clarity where precedence is not obvious.

Use braces for conditional and loop bodies, even when there is one statement; this prevents dangling-`else` mistakes and accidental empty loop bodies. A `while` loop checks before each iteration, while `do-while` executes at least once. `break` exits the nearest loop or switch, `continue` skips to the next loop iteration, and `return` exits the method. Labeled control flow exists, but extracting a method is often clearer than breaking out of several nested loops.

Traditional `switch` statements can fall through when `break` is omitted. Modern switch expressions use arrow labels, avoid accidental fall-through, and can return a value. The allowed selector types and newer pattern-matching features depend on the Java language version; use a project's configured release level rather than assuming every syntax works on Java 8.

### Methods, access, and polymorphism

A method signature consists of its name and parameter types in order; the return type alone cannot distinguish overloads. Overloading selects among parameter lists at compile time. Overriding supplies a compatible instance-method implementation in a subtype and dispatches based on the runtime object. Static methods are hidden rather than overridden, and private methods are not inherited for overriding. An override cannot reduce the visibility of the method it replaces.

Java always passes arguments by value. For an object argument, the copied value is a reference: a method may mutate the referenced object, but reassigning its parameter does not reassign the caller's variable. Varargs (`type... values`) are received as an array and must be the final parameter. Recursive methods need a base case and must account for stack-depth limits.

| Access level | Same class | Same package | Subclass in another package | Unrelated package |
| --- | --- | --- | --- | --- |
| `private` | Yes | No | No | No |
| package-private (no modifier) | Yes | Yes | No | No |
| `protected` | Yes | Yes | Yes, subject to protected-access rules | No |
| `public` | Yes | Yes | Yes | Yes |

Only `public` or package-private top-level classes are allowed. Prefer the least visibility that meets the API requirement; encapsulation is more than adding getters and setters, and setters should preserve the object's invariants.

### Packages, enums, nested types, and metadata

- **Packages** group related types and provide a namespace and package-level access boundary. The `package` declaration must match the source layout convention; imports make types available by simple name but do not copy or load them.
- **Enums** define a closed set of named instances. They can have fields, constructors, and methods, making them safer than integer or string constants. Use `EnumSet` or `EnumMap` for enum-keyed data when appropriate.
- **Nested types** are declared inside another type. A static nested class has no implicit outer-instance reference; a non-static inner class does. Local and anonymous classes have narrower scope. Prefer a lambda over an anonymous class for a simple functional-interface implementation.
- **Annotations** attach structured metadata to declarations. `@Retention` controls whether metadata is available only in source, in class files, or at runtime; `@Target` restricts where it can be used. An annotation has no behavior by itself—compilers, frameworks, or annotation processors interpret it.
- **Reflection** inspects or invokes types and members at runtime. It is useful for frameworks and tooling, but it weakens compile-time guarantees and can encounter access restrictions, especially across Java modules. Prefer ordinary interfaces and direct calls for application logic.

### Type conversions and casts

Widening primitive conversions are generally implicit when they preserve the language's permitted range relationship; narrowing conversions require a cast and may lose information. Reference upcasts are safe and implicit. A downcast is checked at runtime and can throw `ClassCastException`; use pattern matching with `instanceof` where supported by the project's Java version. Casting does not transform an object's runtime class. Boxing and unboxing convert between primitive values and wrappers, and unboxing `null` throws `NullPointerException`.

### Arrays and traversal

An array is a fixed-length object whose elements all have the declared component type. Its valid indexes are `0` through `length - 1`; elements receive type-appropriate default values. Use `array.length` (a field) rather than `length()`. Arrays can hold primitives or references; a reference array can still throw `ArrayStoreException` when its runtime component type rejects an assigned value.

```java
import java.util.Arrays;

int[] values = { 7, 2, 9, 2 };
Arrays.sort(values);
System.out.println(Arrays.toString(values)); // [2, 2, 7, 9]

int[] copy = Arrays.copyOf(values, values.length);
System.out.println(Arrays.equals(values, copy)); // true
```

Use an enhanced `for` loop for straightforward element traversal and an indexed loop when the position matters. Assigning `int[] alias = values` copies only the reference, not the array. Use `Arrays.copyOf`, `clone`, or `System.arraycopy` for a shallow array copy. Two-dimensional Java arrays are arrays of arrays and may be jagged. Prefer collections when the number of elements must grow or shrink dynamically.

### Strings and follow-up reading

`String` is immutable, so transformations return a value that must be captured. Use `equals` for content comparison, not `==`. `StringBuilder` is suitable for repeated single-threaded construction; `StringBuffer` synchronizes individual methods but does not make a multi-call workflow atomic. Use explicit charsets such as `StandardCharsets.UTF_8` when converting between text and bytes. For detailed String pooling, APIs, Unicode, and performance behavior, continue to the [complete String guide](../complete/12-string.md).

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
