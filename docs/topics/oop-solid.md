# OOP and SOLID

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. What are encapsulation and information hiding?

Encapsulation exposes behavior through a controlled API while keeping internal state private. It reduces coupling and protects invariants.

## 2. What is inheritance, and when is it risky?

Inheritance creates an is-a relationship and reuses implementation. It becomes risky when subclasses depend on implementation details or override behavior in surprising ways. Prefer composition for many “uses-a” relationships.

## 3. When should you use an interface instead of an abstract class?

Use an interface to define a contract or capability, especially when unrelated types share behavior. Use an abstract class when types share substantial state or implementation and have an intentional inheritance hierarchy.

## 4. What is polymorphism in Java?

A method call can dispatch to an implementation determined by the runtime object type. It enables replaceable implementations behind the same interface or superclass.

```java
PaymentProcessor processor = new CardProcessor();
PaymentResult result = processor.pay(25.00);
```

## 5. What is method overloading versus overriding?

Overloading declares multiple methods with different parameter lists in the same scope. Overridden methods share the signature and replace behavior inherited from a superclass or interface.

## 6. What is the Single Responsibility Principle?

A class should have one main reason to change. Splitting responsibilities improves testability and reduces accidental side effects.

## 7. What is the Open/Closed Principle?

Code should be open for extension and closed for modification. Interfaces, strategies, and polymorphism allow new behavior without editing stable callers.

## 8. What is the Liskov Substitution Principle?

A subtype must remain valid wherever its supertype is expected. It must preserve preconditions, postconditions, and invariants rather than merely compile.

## 9. What is interface segregation?

Prefer small, role-specific interfaces over broad interfaces. A client should not depend on methods it never uses.

## 10. What is dependency inversion?

High-level policy should depend on abstractions, not low-level implementation. Spring dependency injection is a common mechanism for applying this principle.

## 11. What does composition over inheritance usually mean?

A class delegates a capability to another object instead of inheriting it. This makes behavior easier to swap and avoids deep inheritance hierarchies.

## 12. How do SOLID principles interact?

They reinforce modular boundaries: small responsibilities, open extension, substitutable abstractions, narrow contracts, and abstraction-oriented dependencies.

**Follow-up:** Give an example of a SOLID violation that would become painful during feature growth.

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
