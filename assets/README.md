# Images and Diagrams

Use SVG images for portable, readable diagrams. Mermaid source blocks in topic pages may also be used.

| Asset | Purpose |
|---|---|
| `diagrams/java-prep-roadmap.svg` | Study-roadmap overview |
| `diagrams/jvm-memory.svg` | JVM memory-area overview |
| `diagrams/microservices.svg` | Distributed microservice architecture |
| `diagrams/java-versions.svg` | Java 8, 17, and 21 feature roadmap |
| `diagrams/java-backend-architecture.svg` | Spring Boot microservices architecture |
| `diagrams/kafka-architecture.svg` | Kafka topic, partition, consumer, and offset overview |
| `diagrams/redis-cache-flow.svg` | Redis cache-aside architecture and Java flow |
| `diagrams/reference-learning-map.svg` | Mapping from reference sources to Java interview guide topics |
| `diagrams/design-pattern-selection.svg` | Visual guide for choosing a pattern category based on what varies |
| `images/api-gateway-pdf/` | 17 API Gateway example PNGs, organized by service and implementation section in the complete Microservices guide |
| `../docs/topics/java-versions-8-17-21.md` | Detailed Java 8, 17, and 21 features with examples |

To add an image:

```markdown
![Java interview preparation roadmap](diagrams/java-prep-roadmap.svg)
```

Prefer local assets over remote image links so the repository remains usable offline.
