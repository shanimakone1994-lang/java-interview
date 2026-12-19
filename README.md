# ☕ Java Interview Preparation Guide

A practical, image-supported study guide for Java and backend interviews. The repository combines core language concepts, JVM internals, concurrency, Spring Boot, databases, messaging, cloud-native systems, and system design.

**📚 [Open the Java Interview Topic Index](docs/topic-index.md)** — browse all 538 core questions, study guides, and supplemental practice.

![Java preparation roadmap](assets/diagrams/java-prep-roadmap.svg)

## Table of Contents

- [🎯 Overview](#-overview)
- [✨ Key Features](#-key-features)
- [🏗️ Architecture](#-architecture)
- [📦 Study Tracks](#-study-tracks)
- [🔧 Tech Stack](#-tech-stack)
- [🚀 Quick Start](#-quick-start)
- [🎛️ Repository Navigation](#-repository-navigation)
- [📊 Interview Readiness](#-interview-readiness)
- [💡 Study Method](#-study-method)
- [📋 Revision Cheat-Sheet](#-revision-cheat-sheet)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [🙏 Acknowledgements & References](#-acknowledgements--references)
- [🌱 Spring Boot](#-spring-boot)
- [☁️ Microservices](#-microservices)
- [☕ Java 8, 17 & 21 Features](#-java-8-17-21-features)

## 🎯 Overview

Use this guide to prepare from fundamentals through senior backend engineering topics. Each topic page contains concise interview answers, code examples, diagrams, follow-up questions, and a short practice checklist.

The content is original and reorganized around one-topic-at-a-time learning. Questions are indexed once, and repeated concepts are linked instead of copied.

## ✨ Key Features

| Feature | Benefit |
|---|---|
| 🧭 One central index | Jump directly to a topic |
| 🖼️ Local diagrams and Mermaid | Visual explanations that work in GitHub |
| 🎚️ Junior, middle, and senior depth | Calibrate answers to role level |
| 💻 Runnable code snippets | Practice concepts instead of memorizing text |
| 🔗 Cross-topic links | Revise dependencies and follow-ups |
| ✅ Progress checklist | Track readiness by study track |

## 🏗️ Architecture

This guide uses a representative Spring Boot microservices architecture to explain backend interview topics.

![Java backend microservices architecture](assets/diagrams/java-backend-architecture.svg)

### Architecture Highlights

- 🌐 **API Gateway** provides the single application entry point, routing, authentication, and rate limiting.
- ⚙️ **Config Server** centralizes environment-specific configuration.
- 🔍 **Service Registry** supports dynamic service discovery and instance health.
- 🛍️ **Business services** isolate catalog, inventory, order, and payment responsibilities.
- 📨 **Kafka** carries asynchronous domain events between services.
- 🗄️ **PostgreSQL** follows a database-per-service ownership model.
- 🔐 **Keycloak** provides OAuth2/OIDC authentication and authorization.
- 📊 **Observability** combines metrics, logs, dashboards, and distributed tracing.

```mermaid
flowchart LR
    User[Customer / Administrator] --> Web[Web Application]
    Web --> Gateway[API Gateway]
    Gateway --> Catalog[Catalog Service]
    Gateway --> Inventory[Inventory Service]
    Gateway --> Order[Order Service]
    Gateway --> Payment[Payment Service]

    Order -->|OrderCreated| Kafka[Apache Kafka]
    Payment -->|PaymentConfirmed| Kafka
    Kafka --> Inventory

    Catalog --> CatalogDB[(Catalog DB)]
    Inventory --> InventoryDB[(Inventory DB)]
    Order --> OrderDB[(Order DB)]
    Payment --> PaymentDB[(Payment DB)]

    Gateway --> Keycloak[Keycloak]
    Config[Config Server] --> Gateway
    Registry[Service Registry] --> Gateway
```

### Reference-to-Learning Map

![Reference sources and Java interview learning map](assets/diagrams/reference-learning-map.svg)

The guide combines broad interview references with official platform documentation, organizes topics in 21 groups, and presents one duplicate-free 538-question library.

## 📦 Study Tracks

| Track | Topics |
|---|---|
| Complete Interview Library | [538-question library](docs/topic-index.md#complete-interview-library) — 21 topic guides with detailed answers, examples, and diagrams |
| 1. Core Java Foundations | [Java Basics](docs/topics/java-basics.md), [OOP & SOLID](docs/topics/oop-solid.md), [Collections](docs/topics/collections.md), [Exceptions](docs/topics/exceptions.md), [String & Immutability](docs/topic-index.md#core-java-study-guides), [Generics](docs/topics/generics.md), [Streams](docs/complete/08-stream-api.md), [I/O](docs/topics/io.md) |
| 2. Advanced Java and JVM | [JVM & GC](docs/topics/jvm-memory.md), [Practical Java Memory](docs/topics/java-memory-guide.md), [HashMap internals](docs/complete/10-hashmap.md), [Concurrency](docs/complete/09-concurrency.md), [CompletableFuture](docs/complete/19-completablefuture.md), [Java 8 Stream Coding Q&A](docs/complete/22-senior-java-stream-coding.md), [Modern Java](docs/topics/modern-java.md), [Java 8, 17 & 21](docs/topics/java-versions-8-17-21.md) |
| 3. Design Patterns | [Design Patterns Q&A](docs/complete/02-design-patterns.md), [OOP & SOLID](docs/topics/oop-solid.md) |
| 4. Backend and Data | [SQL & JDBC](docs/topics/sql-jdbc.md), [REST & HTTP](docs/topics/rest-http.md), [Spring & Spring Boot](docs/topics/spring-boot.md), [JPA](docs/topics/jpa.md), [Transactions](docs/complete/11-transactions.md), [Redis](docs/complete/21-redis.md) |
| 5. Distributed Systems | [Microservices](docs/topics/microservices.md), [Kafka](docs/topics/kafka.md), [Docker & Kubernetes](docs/topics/docker-kubernetes.md), [Observability](docs/topics/observability.md), [OpenTelemetry + Spring Boot](docs/topics/opentelemetry-spring-boot.md) |
| 6. Engineering Practice | [Testing](docs/topics/testing.md), [Build & CI/CD](docs/topics/build-cicd.md), [System Design](docs/topics/system-design.md), [Coding Practice](docs/topics/coding-practice.md) |

## 🔧 Tech Stack

- Markdown and Mermaid for portable documentation
- Java 17+ examples
- Spring Boot 3 concepts
- Maven and Gradle references
- Docker, Kubernetes, Kafka, PostgreSQL, Redis
- JUnit 5, Mockito, Testcontainers

## 🚀 Quick Start

1. Start with [Core Java](docs/topic-index.md#core-java-study-guides): language basics, OOP, collections, exceptions, and generics.
2. Continue to [Advanced Java and JVM](docs/topic-index.md#advanced-java-and-jvm): memory, collections internals, concurrency, and asynchronous programming.
3. Study [Design Patterns](docs/topic-index.md#design-patterns) after understanding OOP and SOLID.
4. Learn [Backend and Data](docs/topic-index.md#backend-and-data): SQL, REST, Spring Boot, persistence, and transactions.
5. Move to [Microservices](docs/topic-index.md#microservices), messaging, containers, and observability.
6. Finish with testing, system design, and [coding practice](docs/topics/coding-practice.md).

```bash
git clone <your-repository-url>
cd java-interview-preparation
code .
```

## 🎛️ Repository Navigation

- [Question index](docs/topic-index.md)
- [Diagram catalog](assets/README.md)
- [Study plan](docs/study-plan.md)
- [Contributing guide](CONTRIBUTING.md)
- [Code of conduct](CODE_OF_CONDUCT.md)

## 📊 Interview Readiness

- [ ] Can explain Java fundamentals without relying on code alone
- [ ] Can compare collection implementations and justify choices
- [ ] Can reason about memory, GC, and thread safety
- [ ] Can write Spring Boot APIs and test them
- [ ] Can explain transactions, messaging, and distributed failure modes
- [ ] Can discuss trade-offs in a system-design interview

## 💡 Study Method

Use the **three-pass technique**:

1. **Recall:** read the question, close the answer, explain it aloud.
2. **Prove:** write a small example or draw the lifecycle.
3. **Extend:** answer the linked senior follow-up and trade-offs.

> A strong answer names the mechanism, states the trade-off, gives an example, and explains how you would validate it.

## 📋 Revision Cheat-Sheet

| Area | Remember |
|---|---|
| equals/hashCode | Equal objects must have equal hash codes |
| Collections | Choose by lookup, order, uniqueness, and thread-safety requirements |
| Concurrency | Visibility, atomicity, and liveness are separate concerns |
| JVM | Heap, stack, class metadata, and native memory serve different purposes |
| Spring | IoC creates and wires objects; proxies add cross-cutting behavior |
| Transactions | Required vs requires-new and checked-exception rollback have interview value |
| Kafka | Keys determine partition affinity; delivery guarantees depend on producer, broker, and consumer settings |
| Kubernetes | Probe, resource, and rollout configuration affects availability |

## 🌱 Spring Boot

Study Spring Boot dependency injection, bean lifecycle, auto-configuration, proxies, transactions, REST APIs, testing, and production configuration.

| Resource | Format |
|---|---|
| [Spring & Spring Boot quick guide](docs/topics/spring-boot.md) | Quick revision |
| [Complete Spring / Spring Boot guide](docs/complete/05-spring-springboot.md) | 29 detailed interview questions |
| [REST / HTTP](docs/complete/06-rest-http.md) | API and HTTP fundamentals |
| [JPA / Hibernate](docs/complete/16-hibernate-jpa.md) | Persistence and ORM questions |
| [Transactions](docs/complete/11-transactions.md) | ACID, isolation, propagation, and rollback |

## ☁️ Microservices

Study service boundaries, API gateways, service discovery, Kafka events, resilient communication, database ownership, security, observability, Docker, and Kubernetes.

| Resource | Format |
|---|---|
| [Microservices quick guide](docs/topics/microservices.md) | Quick revision |
| [Complete Microservices guide](docs/complete/17-microservices.md) | 26 detailed interview questions |
| [Kafka](docs/complete/15-kafka.md) | Messaging and event streaming |
| [Docker & Kubernetes](docs/complete/14-docker-kubernetes.md) | Containers and orchestration |
| [Observability](docs/topics/observability.md) | Logs, metrics, traces, and alerts |
| [Java backend architecture](assets/diagrams/java-backend-architecture.svg) | Visual architecture reference |

## ☕ Java 8, 17 & 21 Features

![Java feature progression from Java 8 through Java 17 and Java 21](assets/diagrams/java-versions.svg)

- [Detailed feature guide](docs/topics/java-versions-8-17-21.md)
- [Java 8 topics](docs/topics/java-versions-8-17-21.md#java-8): lambdas, functional interfaces, Streams, `Optional`, `java.time`, and default methods
- [Java 17 LTS topics](docs/topics/java-versions-8-17-21.md#java-17-lts): records, sealed classes, pattern matching, and text blocks
- [Java 21 LTS topics](docs/topics/java-versions-8-17-21.md#java-21-lts): virtual threads, record patterns, and sequenced collections

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions should add original explanations, place each question in only one topic page, and include an image or diagram where a visual improves comprehension.

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## 🙏 Acknowledgements & References

This guide uses the following public repositories and resources for topic discovery and inspiration:

- [sudheerj/java-interview-questions](https://github.com/sudheerj/java-interview-questions)
- [DeepakVadgama/java-interview](https://github.com/DeepakVadgama/java-interview)
- [DevInterview Java questions](https://devinterview.io/questions/web-and-mobile-development/java-interview-questions/)
- [ViacheslavChernyshov/java-interview-questions-and-answers](https://github.com/ViacheslavChernyshov/java-interview-questions-and-answers)
- [Spring Boot Microservices Series V2](https://github.com/rajadilipkolli/spring-boot-microservices-series-v2)
- [Official Java documentation](https://docs.oracle.com/en/java/)
- [Spring Framework documentation](https://docs.spring.io/)
- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [Redis documentation](https://redis.io/docs/latest/)
- [Kubernetes documentation](https://kubernetes.io/docs/)
