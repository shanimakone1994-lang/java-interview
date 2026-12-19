# Observability

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

For hands-on distributed tracing setup, see the [OpenTelemetry with Spring Boot guide](opentelemetry-spring-boot.md), which covers how telemetry flows, Java-agent and Spring-native setup, OTLP export, and context propagation.

## 1. What are logs, metrics, and traces?

Logs record discrete events. Metrics aggregate measurements over time. Traces follow a request across services.

## 2. What is the RED method?

RED monitors request rate, errors, and duration for services. It is useful for traffic-facing APIs.

## 3. What is the USE method?

USE monitors utilization, saturation, and errors for infrastructure resources.

## 4. What is distributed tracing?

Tracing propagates trace and span identifiers through a request and service calls, producing a timeline and dependency graph.

## 5. What is a correlation ID?

A request or business ID carried across logs and services to connect related events. It should not contain sensitive data.

## 6. What metrics should a Java service expose?

Monitor HTTP latency and errors, JVM heap and GC, thread pools, database pool usage, queues, and business operations.

## 7. What is sampling?

Sampling retains a fraction of traces to control cost. Choose strategies based on service criticality and preserve all or more data for failures where practical.

## 8. How should alerts be designed?

Alert on symptoms with actionable thresholds, not every noisy counter. Include service context, dashboard links, runbooks, and severity.

## 9. What is OpenTelemetry?

OpenTelemetry (OTel) is a vendor-neutral framework for creating and exporting traces, metrics, and logs. Instrumentation observes application operations, an SDK adds service metadata and sampling, and OTLP sends telemetry to a collector or backend. It standardizes telemetry generation and transport; it is not itself a storage backend or dashboard.

In Spring Boot, a common choice is the OpenTelemetry Java agent for broad automatic instrumentation, or Actuator with Micrometer Tracing and the OpenTelemetry bridge for Spring-managed configuration. Avoid overlapping instrumentation that creates duplicate spans. See the [Spring Boot OpenTelemetry setup guide](opentelemetry-spring-boot.md) for dependencies, configuration, and troubleshooting.

**Follow-up:** Explain how you would investigate an increase in payment API p95 latency.

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
