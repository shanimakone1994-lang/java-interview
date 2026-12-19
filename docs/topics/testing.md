# Java Testing

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. What is the testing pyramid?

Many fast unit tests, fewer integration tests, and a small set of broad end-to-end checks give rapid feedback without excessive maintenance.

## 2. What is a unit test?

It verifies a small piece of behavior in isolation, with controlled dependencies and no external infrastructure.

## 3. What is mock-based testing useful for?

Mocks replace collaborators to assert interactions or force rare outcomes. Assert observable behavior as the primary evidence and interactions only when interaction is the contract.

## 4. What is JUnit 5?

JUnit 5 is the Java test framework API with annotations, lifecycle hooks, parameterized tests, dynamic tests, and assertions.

## 5. What is Mockito used for?

Mockito creates test doubles and stubs or verifies calls. Use it sparingly for expensive or nondeterministic dependencies.

## 6. What is Testcontainers?

It runs real dependencies, such as PostgreSQL or Kafka, in disposable containers. This improves integration confidence but requires Docker and adds startup cost.

## 7. What is mutation testing?

A mutation runner changes small pieces of code to verify that tests detect incorrect behavior. It measures test-suite sensitivity beyond raw coverage.

## 8. How should Spring Boot tests be scoped?

Use plain unit tests for logic, `@WebMvcTest` for web slices, `@DataJpaTest` for persistence slices, and full integration tests only when the cost is justified.

**Follow-up:** How would you test an asynchronous Kafka consumer without testing implementation timing accidentally?

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
