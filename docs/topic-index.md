# 📚 Java Interview Preparation — Reference Index

<div align="right"><a href="../README.md">🏠 Back to README</a></div>

This page is the central navigation point for the complete Java interview preparation guide.

## Table of Contents

- [🎯 Overview](#overview)
- [📖 538-Question Complete Library](#complete-interview-library)
- [☕ Core Java Study Guides](#core-java-study-guides)
- [🚀 Advanced Java and JVM](#advanced-java-and-jvm)
- [🧩 Design Patterns](#design-patterns)
- [🌱 Backend and Data](#backend-and-data)
- [🌱 Spring Boot](#spring-boot)
- [☁️ Microservices](#microservices)
- [☁️ Distributed Systems and Delivery](#distributed-systems-and-delivery)
- [🖼️ Diagrams and Images](#diagrams-and-images)
- [🗺️ Study and Practice Resources](#study-and-practice-resources)
- [📚 References](#references)
- [☕ Java 8, 17 & 21 Features](#java-8-17-21-features)
- [🧑‍💼 Senior Java Engineer Guide](#senior-java-engineer-guide)

## <a id="overview"></a>🎯 Overview

Use this index to select a topic, open its detailed guide, then revisit linked concepts in the short study guides.

- [Home README](../README.md)
- [Study plan](study-plan.md)
- [Diagram catalog](../assets/README.md)
- [Contributing guide](../CONTRIBUTING.md)
- [Code of conduct](../CODE_OF_CONDUCT.md)

## <a id="complete-interview-library"></a>📖 538-Question Complete Library

Follow the groups in order: core Java first, then advanced runtime topics, design patterns, backend development, and distributed systems. The numbers in filenames are catalog IDs, not the recommended study order. Each file contains its complete question set with detailed explanations, examples, trade-offs, depth notes, and follow-up points.

### Core Java foundations

| Topic | Questions | Detailed guide |
|---|---:|---|
| OOP & SOLID | 22 | [OOP & SOLID](complete/18-oop-solid.md) |
| Collections | 30 | [Collections](complete/04-collections.md) |
| Exceptions | 29 | [Exceptions](complete/07-exceptions.md) |
| String | 23 | [String](complete/12-string.md) |
| Immutability | 29 | [Immutability](complete/13-immutability.md) |
| Records & Generics | 27 | [Records & Generics](complete/20-records-generics.md) |
| Stream API | 29 | [Stream API](complete/08-stream-api.md) |

### Advanced Java and JVM

| Topic | Questions | Detailed guide |
|---|---:|---|
| Memory & Garbage Collection | 28 | [Memory & Garbage Collection](complete/03-memory-gc.md) |
| HashMap, equals & hashCode | 29 | [HashMap / equals / hashCode](complete/10-hashmap.md) |
| Concurrency | 27 | [Concurrency](complete/09-concurrency.md) |
| CompletableFuture & Asynchrony | 28 | [CompletableFuture & Asynchrony](complete/19-completablefuture.md) |

### Design Patterns

| Topic | Questions | Detailed guide |
|---|---:|---|
| Design Patterns | 16 | [Design Patterns](complete/02-design-patterns.md) |

### Backend and data

| Topic | Questions | Detailed guide |
|---|---:|---|
| Databases, SQL & PostgreSQL | 21 | [Databases / SQL / PostgreSQL](complete/01-databases-sql-postgresql.md) |
| Spring & Spring Boot | 29 | [Spring / Spring Boot](complete/05-spring-springboot.md) |
| REST / HTTP | 17 | [REST / HTTP](complete/06-rest-http.md) |
| Transactions | 22 | [Transactions](complete/11-transactions.md) |
| Hibernate / JPA | 30 | [Hibernate / JPA](complete/16-hibernate-jpa.md) |

### Distributed systems and operations

| Topic | Questions | Detailed guide |
|---|---:|---|
| Microservices | 26 | [Microservices](complete/17-microservices.md) |
| Kafka | 30 | [Kafka](complete/15-kafka.md) |
| Redis | 22 | [Redis](complete/21-redis.md) |
| Docker / Kubernetes | 24 | [Docker & Kubernetes](complete/14-docker-kubernetes.md) |

**Total: 538 questions across 21 topic groups.**

**Supplemental practice:** [48 senior Java 8 Stream coding questions with solutions](complete/22-senior-java-stream-coding.md). This extra practice set is not included in the 538-question catalog total.

## <a id="core-java-study-guides"></a>☕ Core Java Study Guides

| Topic | Quick Guide | Complete Guide |
|---|---|---|
| Reference-site concept map | [Java Concept of the Day coverage map](topics/java-concepts-coverage.md) | — |
| Java basics | [Java Basics](topics/java-basics.md) | — |
| OOP and SOLID | [OOP & SOLID](topics/oop-solid.md) | [OOP & SOLID](complete/18-oop-solid.md) |
| Collections | [Collections](topics/collections.md) | [Collections](complete/04-collections.md) |
| Generics | [Generics](topics/generics.md) | [Records & Generics](complete/20-records-generics.md) |
| Exceptions | [Exceptions](topics/exceptions.md) | [Exceptions](complete/07-exceptions.md) |
| Java I/O | [I/O](topics/io.md) | — |
| String | — | [String](complete/12-string.md) |
| Immutability | — | [Immutability](complete/13-immutability.md) |

## <a id="advanced-java-and-jvm"></a>🚀 Advanced Java and JVM

| Topic | Quick Guide | Complete Guide |
|---|---|---|
| JVM memory and garbage collection | [JVM & GC](topics/jvm-memory.md), [Practical Java Memory Guide](topics/java-memory-guide.md) | [Memory & GC](complete/03-memory-gc.md) |
| Concurrency | [Concurrency](topics/concurrency.md) | [Concurrency](complete/09-concurrency.md) |
| Modern Java | [Modern Java](topics/modern-java.md) | [Records & Generics](complete/20-records-generics.md) |
| CompletableFuture | — | [CompletableFuture & Asynchrony](complete/19-completablefuture.md) |
| HashMap internals | — | [HashMap / equals / hashCode](complete/10-hashmap.md) |
| Stream API | — | [Stream API concepts](complete/08-stream-api.md), [Senior Java 8 coding problems](complete/22-senior-java-stream-coding.md) |

## <a id="design-patterns"></a>🧩 Design Patterns

- [Complete Design Patterns interview guide — 16 questions](complete/02-design-patterns.md)
- [OOP & SOLID foundations](complete/18-oop-solid.md)

## <a id="backend-and-data"></a>🌱 Backend and Data

| Topic | Quick Guide | Complete Guide |
|---|---|---|
| Spring and Spring Boot | [Spring Boot](topics/spring-boot.md) | [Spring / Spring Boot](complete/05-spring-springboot.md) |
| REST and HTTP | [REST & HTTP](topics/rest-http.md) | [REST / HTTP](complete/06-rest-http.md) |
| SQL and JDBC | [SQL & JDBC](topics/sql-jdbc.md) | [Databases / SQL / PostgreSQL](complete/01-databases-sql-postgresql.md) |
| JPA and Hibernate | [JPA](topics/jpa.md) | [Hibernate / JPA](complete/16-hibernate-jpa.md) |
| Transactions | — | [Transactions](complete/11-transactions.md) |
| Testing | [Testing](topics/testing.md) | — |
| Redis | — | [Redis](complete/21-redis.md) |

## <a id="spring-boot"></a>🌱 Spring Boot

- [Spring & Spring Boot quick guide](topics/spring-boot.md)
- [Complete Spring / Spring Boot guide — 29 questions](complete/05-spring-springboot.md)
- [REST / HTTP — 17 questions](complete/06-rest-http.md)
- [Transactions — 22 questions](complete/11-transactions.md)
- [Hibernate / JPA — 30 questions](complete/16-hibernate-jpa.md)
- [Redis — 22 questions](complete/21-redis.md)

## <a id="microservices"></a>☁️ Microservices

- [Microservices quick guide](topics/microservices.md)
- [Complete Microservices guide — 26 questions](complete/17-microservices.md)
- [Java backend microservices architecture](../assets/diagrams/java-backend-architecture.svg)

## <a id="distributed-systems-and-delivery"></a>☁️ Distributed Systems and Delivery

| Topic | Quick Guide | Complete Guide |
|---|---|---|
| Microservices | [Microservices](topics/microservices.md) | [Microservices](complete/17-microservices.md) |
| Kafka | [Kafka](topics/kafka.md) | [Kafka](complete/15-kafka.md) |
| Docker and Kubernetes | [Docker & Kubernetes](topics/docker-kubernetes.md) | [Docker & Kubernetes](complete/14-docker-kubernetes.md) |
| Observability | [Observability](topics/observability.md), [OpenTelemetry with Spring Boot](topics/opentelemetry-spring-boot.md) | — |
| Build and CI/CD | [Build & CI/CD](topics/build-cicd.md) | — |
| System design | [System Design](topics/system-design.md) | — |
| Generative AI | [Retrieval-Augmented Generation (RAG)](topics/rag.md), [Spring AI RAG example project](topics/spring-ai-rag.md) | — |
| Coding practice | [Coding Practice](topics/coding-practice.md) | — |

## <a id="diagrams-and-images"></a>🖼️ Diagrams and Images

- [Java preparation roadmap](../assets/diagrams/java-prep-roadmap.svg)
- [Java 8, 17, and 21 feature roadmap](../assets/diagrams/java-versions.svg)
- [JVM memory overview](../assets/diagrams/jvm-memory.svg)
- [Java backend microservices architecture](../assets/diagrams/java-backend-architecture.svg)
- [Kafka topic, partition, consumer, and offset overview](../assets/diagrams/kafka-architecture.svg)
- [Redis cache-aside architecture](../assets/diagrams/redis-cache-flow.svg)
- [All diagrams and image guidelines](../assets/README.md)

## <a id="study-and-practice-resources"></a>🗺️ Study and Practice Resources

- [Study plan](study-plan.md)
- [Java interview homepage](../README.md)
- [Contribution instructions](../CONTRIBUTING.md)
- [License](../LICENSE)

## <a id="references"></a>📚 References

![Reference sources and Java interview learning map](../assets/diagrams/reference-learning-map.svg)

### Source Coverage Map

| Reference | Primary coverage | This guide's destination |
|---|---|---|
| [Sudheer J — Java Interview Questions](https://github.com/sudheerj/java-interview-questions) | Broad Java topic discovery, framework concepts, and common interview questions | Core Java, Spring, collections, concurrency, JVM, REST, and microservices guides |
| [Deepak Vadgama — Java Interview](https://github.com/DeepakVadgama/java-interview) | Core Java revision, memory model, concurrency, JVM, design, SQL, and web topics | Quick revision guides plus complete 538-question library |
| [DevInterview — Java Interview Questions](https://devinterview.io/questions/web-and-mobile-development/java-interview-questions/) | Topic organization and backend interview categories | Central topic index and role-level explanations |
| [Viacheslav Chernyshov — Java Interview Questions and Answers](https://github.com/ViacheslavChernyshov/java-interview-questions-and-answers) | Java, Spring, Kafka, Redis, SQL, Docker, Kubernetes, and senior-depth backend topics | 21 complete topic guides and visual diagrams |
| [Spring Boot Microservices Series V2](https://github.com/rajadilipkolli/spring-boot-microservices-series-v2) | Microservices architecture, observability, security, Kafka, Kubernetes, and deployment | Spring Boot, microservices, Kafka, Docker/Kubernetes, observability, and architecture diagram |
| [Official Java Documentation](https://docs.oracle.com/en/java/) | Language and Java platform reference | Java basics, modern Java, concurrency, I/O, collections, and JVM topics |
| [Official Spring Documentation](https://docs.spring.io/) | Spring Framework and Spring Boot behavior | Spring, AOP, transactions, MVC, data, security, and testing topics |
| [Apache Kafka Documentation](https://kafka.apache.org/documentation/) | Topics, partitions, consumer groups, offsets, replication, and delivery semantics | Complete Kafka guide and Kafka architecture diagram |
| [Redis Documentation](https://redis.io/docs/latest/) | Redis data structures, persistence, clustering, caching, and operations | Complete Redis guide and cache-aside diagram |
| [Kubernetes Documentation](https://kubernetes.io/docs/) | Pods, Services, probes, Deployments, scaling, Secrets, and networking | Docker/Kubernetes guide and backend architecture diagram |
| [Java Concept of the Day](https://javaconceptoftheday.com/) | Java language, collections, concurrency, JVM, Java releases, JDBC, Spring, and coding-practice topic discovery | [Original concept coverage map](topics/java-concepts-coverage.md) plus the linked Java and backend guides |

> **Coverage statement:** The repository uses these sources for topic discovery and validation. The 538-question library is organized as one original, duplicate-free question set; it does not copy or reproduce complete answer sets from source repositories.

- [Sudheer J — Java Interview Questions](https://github.com/sudheerj/java-interview-questions)
- [Deepak Vadgama — Java Interview](https://github.com/DeepakVadgama/java-interview)
- [DevInterview — Java Interview Questions](https://devinterview.io/questions/web-and-mobile-development/java-interview-questions/)
- [Viacheslav Chernyshov — Java Interview Questions and Answers](https://github.com/ViacheslavChernyshov/java-interview-questions-and-answers)
- [Spring Boot Microservices Series V2](https://github.com/rajadilipkolli/spring-boot-microservices-series-v2)
- [Official Java Documentation](https://docs.oracle.com/en/java/)
- [Official Spring Documentation](https://docs.spring.io/)
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [Redis Documentation](https://redis.io/docs/latest/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

## <a id="java-8-17-21-features"></a>☕ Java 8, 17 & 21 Features

![Java feature progression from Java 8 through Java 17 and Java 21](../assets/diagrams/java-versions.svg)

| Version/topic | Feature guide | Related detailed topics |
|---|---|---|
| Java 8 | [Lambdas, functional interfaces, method references, Streams, Optional, `java.time`, default methods, and CompletableFuture](topics/java-versions-8-17-21.md#java-8) | [Stream API](complete/08-stream-api.md), [CompletableFuture](complete/19-completablefuture.md) |
| Java 17 LTS | [Records, sealed classes, pattern matching for `instanceof`, text blocks, and switch expressions](topics/java-versions-8-17-21.md#java-17-lts) | [Records & Generics](complete/20-records-generics.md), [OOP & SOLID](complete/18-oop-solid.md) |
| Java 21 LTS | [Virtual threads, record patterns, pattern matching for `switch`, sequenced collections, and preview APIs](topics/java-versions-8-17-21.md#java-21-lts) | [Concurrency](complete/09-concurrency.md), [CompletableFuture](complete/19-completablefuture.md) |

- [Open the full Java 8, 17, and 21 guide](topics/java-versions-8-17-21.md)
- [Official Java documentation](https://docs.oracle.com/en/java/)

## <a id="senior-java-engineer-guide"></a>🧑‍💼 Senior Java Engineer Guide

- [Senior Java Engineer — Complete Interview Guide](topics/senior-java-engineer.md)
- [Study plan](study-plan.md)
- [Coding practice](topics/coding-practice.md)
- [System design](topics/system-design.md)

<div align="right"><a href="../README.md">🏠 Back to README</a></div>
