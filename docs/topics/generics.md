# Generics

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. What problem do generics solve?

Generics add compile-time type safety and remove many casts. A `List<String>` prevents unrelated types from entering a list and documents the intended element type.

## 2. What is type erasure?

The compiler replaces generic type parameters with bounds or `Object` and removes generic metadata used only at compile time. Therefore `List<String>` and `List<Integer>` share the runtime `List` class.

## 3. Why can't you normally create `T[]` or `new T()`?

Generic type parameters are erased, so runtime array type and constructor availability are uncertain. Use factories, `Class<T>`, or collections instead.

## 4. What do bounded type parameters do?

Bounds restrict the types accepted and expose methods of the bound.

```java
public static <T extends Number> double sum(T value) {
    return value.doubleValue();
}
```

## 5. What is PECS?

**Producer Extends, Consumer Super**: use `? extends T` when reading T-producing values, and `? super T` when writing T-consuming values.

```java
void copy(List<? super String> target, List<? extends String> source) {
    target.addAll(source);
}
```

## 6. Why is `List<String>` not a subtype of `List<Object>`?

Generic types are invariant. A `List<Object>` could contain an `Integer`, which would violate the safety of a `List<String>`.

## 7. What is a raw type?

A raw type names a generic class without type arguments, such as `List`. It bypasses generic safety and exists mainly for legacy binary compatibility.

## 8. What is a bridge method?

After type erasure, the compiler can generate a synthetic method to preserve polymorphic dispatch for a generic implementation. It is not generally an application-level API concern.

## 9. Can multiple type parameters have bounds?

Yes. A parameter can extend one class and multiple interfaces, for example `T extends Serializable & Comparable<T>`.

## 10. How do generics differ from Java reflection?

Generics are primarily static type information enforced by the compiler. Reflection inspects runtime class metadata and may expose type parameters through fields or method signatures.

**Follow-up:** How would you design a small generic cache API that preserves type safety and supports eviction?

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
