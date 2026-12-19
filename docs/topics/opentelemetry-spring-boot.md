# OpenTelemetry with Spring Boot

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

OpenTelemetry (OTel) is a vendor-neutral set of APIs, SDKs, and tools for producing and exporting **traces, metrics, and logs**. It is not a storage backend or dashboard. A Spring Boot service instruments application activity, sends telemetry using OTLP, and a collector or observability backend receives and stores it.

For the broader observability basics, see the [Observability guide](observability.md). For service-health and metric endpoints, see [Spring Boot](spring-boot.md).

## 1. How OpenTelemetry works

A trace represents one operation, such as an HTTP request. It is made of **spans**: timed units of work with names, attributes, events, and parent-child relationships. Trace context (trace ID and span ID) is propagated across supported HTTP and messaging boundaries so that work in multiple services can be connected.

```mermaid
flowchart LR
    Client[HTTP client] -->|trace context| App[Spring Boot service]
    App -->|OTLP telemetry| Collector[OpenTelemetry Collector]
    Collector -->|traces, metrics, logs| Backend[Telemetry backend]
    Backend --> UI[Search, dashboards, alerts]
```

Typical flow:

1. Instrumentation observes framework and application operations (for example, an incoming request, an HTTP client call, or a database operation).
2. The SDK creates and samples telemetry, attaches service/resource attributes, and batches data.
3. An OTLP exporter sends data to an OpenTelemetry Collector or directly to a compatible backend.
4. A collector can add resource attributes, filter or sample data, and export to one or more backends.
5. Engineers search a trace, compare it with metrics, and use trace/log IDs to correlate related events.

OpenTelemetry Context propagation connects spans across process boundaries. A collector is optional, but commonly used to centralize routing and avoid coupling the application to a particular vendor.

## 2. Choose an instrumentation approach

For Spring Boot, there are two common choices. Pick one primary instrumentation path and check for overlap:

| Approach | Best fit | Trade-off |
|---|---|---|
| OpenTelemetry Java agent | Fastest way to instrument a deployed Spring Boot app, often with no application-code changes | Broad automatic instrumentation; configuration is mostly runtime/deployment configuration |
| Spring Boot Actuator + Micrometer Tracing with the OpenTelemetry bridge | Spring-native metrics and tracing configuration, custom Micrometer observations, and actuator integration | Requires application dependencies; auto-instrumentation coverage differs from the Java agent |

Do not casually run the Java agent and another auto-instrumentation setup together: duplicated HTTP/database spans and duplicate metrics can result. If both are needed, deliberately define which component owns each instrumentation signal.

## 3. Fast setup: OpenTelemetry Java agent

This path works well when the goal is to add tracing to an existing Spring Boot deployment without changing application code.

1. Obtain the OpenTelemetry Java agent JAR from the official OpenTelemetry Java instrumentation release and make it available to the runtime image.
2. Configure the service name and OTLP endpoint through deployment environment variables.
3. Start the regular Spring Boot JAR with the agent attached.
4. Verify that the collector/backend receives spans and that the service resource has the expected name.

Example environment configuration for an OTLP/HTTP collector listening on port `4318`:

```text
OTEL_SERVICE_NAME=orders-api
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_TRACES_EXPORTER=otlp
OTEL_METRICS_EXPORTER=otlp
OTEL_LOGS_EXPORTER=none
```

Start the app with the agent:

```text
java -javaagent:/opt/otel/opentelemetry-javaagent.jar -jar app.jar
```

The Java agent uses auto-instrumentation for many common libraries. Support depends on the agent release and the libraries in use; verify the instrumentation list for your exact version. The endpoint above is the OTLP/HTTP base endpoint; signal-specific paths are normally appended by the exporter. If using OTLP/gRPC, use the collector's gRPC listener and the protocol supported by the agent/exporter configuration.

Keep the agent version pinned and upgrade it intentionally. Avoid enabling high-cardinality or sensitive data capture by default.

## 4. Spring-native setup: Actuator and Micrometer Tracing

This example uses Spring Boot 3.x Actuator and Micrometer Tracing with the OpenTelemetry bridge and OTLP exporter. It is a useful choice when Spring-managed observations and metrics are desired. Use versions managed by your Spring Boot dependency management, and verify the property names against the exact Spring Boot minor version used by the project.

### Maven dependencies

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
  <groupId>io.opentelemetry</groupId>
  <artifactId>opentelemetry-exporter-otlp</artifactId>
  <scope>runtime</scope>
</dependency>
```

Let the Spring Boot dependency-management BOM select compatible versions rather than copying arbitrary versions from an example. For a Gradle project, add the same three coordinates as `implementation` dependencies, using `runtimeOnly` for the OTLP exporter if that matches the project's dependency arrangement.

### Configure tracing export

Example `application.yaml` for Spring Boot 3.x:

```yaml
spring:
  application:
    name: orders-api

management:
  tracing:
    sampling:
      probability: 0.10
  otlp:
    tracing:
      endpoint: ${OTEL_EXPORTER_OTLP_ENDPOINT:http://localhost:4318/v1/traces}
```

The sampling probability is a starting point, not a universal production value. At `0.10`, about 10% of eligible traces are sampled by a probabilistic sampler. Choose sampling based on traffic, cost, incident needs, and backend capacity. If the deployment uses a collector, set the endpoint to the collector address reachable from the application container, not `localhost` unless both run in the same network namespace.

Spring Boot 4.x has updated OpenTelemetry configuration properties. Its current reference uses `management.opentelemetry.tracing.export.otlp.endpoint` for trace export, while Spring Boot 3.x uses `management.otlp.tracing.endpoint`. Confirm the relevant properties and dependency setup for the project's exact Boot release. Do not mix the Spring-managed exporter with an agent exporter for the same signal unless duplicate export is intentional.

### Add a useful custom span via Micrometer Observation

Spring Boot's Micrometer observation model can create an observation that the tracing bridge exports as a span. Keep attributes low-cardinality: use stable values such as operation type, not user IDs, order IDs, or raw URLs with identifiers.

```java
import io.micrometer.observation.Observation;
import io.micrometer.observation.ObservationRegistry;
import org.springframework.stereotype.Service;

@Service
public class OrderService {
    private final ObservationRegistry observations;

    public OrderService(ObservationRegistry observations) {
        this.observations = observations;
    }

    public void processOrder() {
        Observation.createNotStarted("order.process", observations)
                .lowCardinalityKeyValue("operation", "process")
                .observe(this::doProcess);
    }

    private void doProcess() {
        // Perform the business operation.
    }
}
```

Use automatic framework instrumentation for standard HTTP/client/database spans where available. Add custom spans or observations around meaningful business operations that are otherwise invisible; avoid wrapping every method, which creates noisy and expensive traces.

## 5. Context propagation and asynchronous work

For an incoming HTTP request, instrumentation typically creates a server span. Supported HTTP clients create child spans and propagate W3C Trace Context headers (`traceparent`, and optionally `tracestate`) to the next service. The downstream service extracts the context and continues the trace.

Use instrumented framework clients and supported context-propagation mechanisms for asynchronous execution. A plain executor or custom thread handoff can lose context if it does not propagate it. Verify the trace across the real boundary (HTTP, messaging, or executor) rather than assuming a trace ID in one service means end-to-end propagation works.

Do not put secrets or personal data in span attributes, baggage, URLs, exception messages, or logs. Baggage is propagated across service boundaries and can increase both exposure and payload size.

## 6. What to instrument and what to inspect

Start with signals that answer operational questions:

- **Traces:** request path, service dependencies, errors, and latency breakdown. Review parent/child spans and ensure important remote calls appear.
- **Metrics:** request rate, error rate, duration histograms, JVM memory/GC, thread pools, connection pools, and queue depth. Use bounded labels.
- **Logs:** structured application events. Correlate with trace and span IDs when the logging setup supports it; do not treat logs as a replacement for traces.

Useful trace attributes include service name/version, deployment environment, HTTP method/route, status code, and dependency operation. Prefer route templates such as `/orders/{id}` rather than raw paths containing IDs. Avoid user identifiers and unbounded values as metric labels: every unique label combination can create a new time series.

## 7. Sampling, reliability, and cost

Sampling reduces telemetry volume. Head sampling decides near the start of a trace and is simple, but may keep or drop a trace before its final outcome is known. Tail sampling can make a decision after observing the trace (for example, keep errors or slow traces), but usually requires traces to pass through a collector configured to buffer and make that decision. Sampling policies must be coordinated so that traces are not accidentally dropped at an earlier stage.

OTel export is generally asynchronous and batched. During shutdown, allow the SDK time to flush. Telemetry export failures should not normally take down the business request path, but monitor exporter health and collector capacity. Telemetry systems are themselves production dependencies: protect endpoints, control resource usage, and plan for backend/collector outages.

## 8. Common setup problems

| Symptom | Check |
|---|---|
| No traces arrive | Agent/SDK loaded, exporter enabled, correct endpoint and protocol, DNS/network, collector receiver and exporter pipeline |
| Service appears with the wrong name | `OTEL_SERVICE_NAME`, Spring application name, resource attributes, and whether multiple SDKs are active |
| Each request creates duplicate spans | Java agent plus library/SDK instrumentation overlap, duplicate dependencies, or multiple exporters |
| Trace stops at a service boundary | Supported client/server instrumentation, context propagation, proxy/gateway header handling, async executor propagation |
| Collector reports refused connection | Container DNS and port; `localhost` refers to the current container, not another Compose service |
| Too many traces or high cost | Sampling policy, noisy instrumentation, batch/export settings, and retention; avoid collecting every method |
| Metrics backend explodes in series count | Unbounded/high-cardinality labels such as IDs, raw paths, or exception messages |
| Export blocks or delays shutdown | Exporter timeout, batch/queue settings, network reachability, and graceful shutdown configuration |

## 9. Interview-ready answer

> OpenTelemetry standardizes how an application creates and exports traces, metrics, and logs. Instrumentation observes framework or business operations, the SDK adds resources and sampling and batches telemetry, and OTLP exports it to a collector or backend. In Spring Boot I would choose either the Java agent for broad low-code auto-instrumentation or Actuator with Micrometer Tracing and the OpenTelemetry bridge for Spring-native configuration. I would configure a stable service name, collector endpoint, and measured sampling policy; verify context propagation across service calls; avoid duplicate instrumentation and high-cardinality or sensitive attributes; and monitor the collector/export path.

## References

- [OpenTelemetry Java documentation](https://opentelemetry.io/docs/languages/java/)
- [OpenTelemetry Java agent configuration](https://opentelemetry.io/docs/zero-code/java/agent/configuration/)
- [OpenTelemetry Collector documentation](https://opentelemetry.io/docs/collector/)
- [Spring Boot observability documentation](https://docs.spring.io/spring-boot/reference/actuator/observability.html)
- [Micrometer Tracing documentation](https://docs.micrometer.io/tracing/reference/)

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
