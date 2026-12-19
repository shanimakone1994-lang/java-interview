# Build and CI/CD

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. What is Maven responsible for?

Maven manages dependency resolution, lifecycle phases, plugins, modules, and convention-based project structure.

## 2. What is Gradle responsible for?

Gradle provides flexible build automation, task graphs, incremental builds, dependency management, and multiple JVM ecosystem integrations.

## 3. What is the difference between Maven and Gradle?

Maven favors declarative convention and stable lifecycle. Gradle favors programmable task graphs and incremental performance. Choose based on team skill and build complexity.

## 4. What belongs in CI?

Compile, unit tests, static analysis, integration tests, packaging, container scanning, and artifact publication.

## 5. What is an artifact repository?

It stores versioned build outputs and dependencies. Maven Central or a private repository is used to distribute them reproducibly.

## 6. What is a reproducible build?

A build that produces the same artifact given the same source and dependencies. Pin versions, lock dependencies where appropriate, and control generated metadata and build environments.

## 7. How should a release pipeline handle secrets?

Use platform secret stores and short-lived credentials. Never write credentials into source, logs, or Docker layers.

**Follow-up:** How would you make a CI pipeline fail fast but still collect useful diagnostics?

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
