# Microservices

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. What is a microservice?

A microservice is an independently deployable business capability with clear ownership, its own runtime boundary, and a data-management strategy. Size is less important than ownership and change independence.

## 2. What is service discovery?

It allows clients or gateways to find currently available service instances. Registration and lookup may be client-side or server-side and require health and liveness information.

## 3. What is an API gateway?

A gateway provides a controlled ingress point for routing, protocol translation, authentication, rate limiting, and cross-cutting policies. It should not become a dense business orchestration layer.

For a local Spring example, route `/users/**` to a User service on port `8081` and `/orders/**` to an Order service on `8082` through Spring Cloud Gateway on `8080`. Spring Cloud Gateway is the modern Spring-native option; Netflix Zuul 1, Ribbon, and Hystrix in older tutorials are legacy and should not be copied as current setup instructions. Keep resource authorization in the services as well as ingress authentication at the gateway.

## 4. What is the database-per-service pattern?

Each service owns and changes its data storage directly. Other services use APIs or events rather than querying internal tables.

## 5. What is the Saga pattern?

A Saga coordinates a business transaction across services by a sequence of local transactions with compensating actions when a later step fails.

## 6. What is choreography versus orchestration?

Choreography lets services react to events without a central coordinator. Orchestration uses a service or workflow engine to direct the sequence.

## 7. What is circuit breaking?

A circuit breaker stops repeated calls to a failing dependency and gives it time to recover. It changes between closed, open, and half-open states and should have fallback semantics.

## 8. What is bulkhead isolation?

Bulkheads separate capacity pools so a failure in one workload cannot consume all threads or connections. It limits blast radius.

## 9. What is exponential backoff with jitter?

Retry delays increase over time, and random jitter reduces synchronized retries. Only retry operations that are safe or supported by idempotency keys.

## 10. How do you secure service-to-service traffic?

Use workload identities, mutual TLS or a service mesh when needed, short-lived tokens, authorization checks, and secure secret delivery.

![Java backend microservices architecture](../../assets/diagrams/java-backend-architecture.svg)

**Follow-up:** Design a checkout flow that spans inventory, payment, and order services.

For the configuration example and local run flow, see the [complete Microservices guide](../complete/17-microservices.md#9-api-gateway).

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
