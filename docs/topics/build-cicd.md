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

## A safe everyday Git workflow

| Goal | Typical command |
|---|---|
| Get a repository | `git clone <url>` |
| Check the working tree | `git status` and `git diff` |
| Stage and commit a focused change | `git add <paths>` then `git commit -m "message"` |
| Inspect history or branches | `git log --oneline` and `git branch --all` |
| Update a local branch | `git fetch` then review and merge or rebase the intended upstream |
| Publish a branch | `git push -u origin <branch>` |

Review staged changes with `git diff --cached` before committing. Do not use `git push --force` as a routine fix; if rewriting a branch is necessary, coordinate first and prefer `--force-with-lease` so an unexpected remote update is not silently overwritten.

## Common Maven checks

- `mvn test` compiles and runs the test phase.
- `mvn package` runs the lifecycle through packaging, including earlier phases such as test.
- `mvn clean verify` removes prior build output and runs verification checks.
- `mvn dependency:tree` helps inspect resolved dependency paths and conflicts.
- `mvn -DskipTests package` skips test execution but may still compile tests; do not use it as evidence that the change is tested.

Use the Maven Wrapper (`mvnw`/`mvnw.cmd`) when the repository provides it so contributors use the project's pinned Maven version.

**Follow-up:** How would you make a CI pipeline fail fast but still collect useful diagnostics?

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
