# 14. Docker / Kubernetes

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. Containerization
Containerization packages application files, dependencies, and runtime configuration into an image that runs as an isolated process. Containers share the host kernel and typically start faster than virtual machines, while image layers make build and distribution efficient. Isolation is useful for repeatability and deployment, but kernel and host security still apply. A container should remain replaceable and stateless unless a volume or external state is explicitly designed.
**Mechanism / trade-off:** Docker bundles JAR, JVM, OS libraries, and config; Kubernetes schedules and replaces containers.
**Depth:** Junior: packaged runtime. Middle: image and isolation. Senior: kernel, supply chain, and resource limits.
**Pitfalls / follow-up:** A container is not a VM or complete security boundary.

## 2. Container vs VM
Containers isolate processes using host kernel features, while VMs virtualize hardware and run guest operating systems. Containers use less overhead and start quickly, but their isolation depends on kernel namespaces and controls. VMs provide stronger hardware and kernel separation and are useful for mixed OS or untrusted workloads. The choice depends on isolation, startup, image, and operational cost.
**Mechanism / example:** Kubernetes nodes run container runtimes, while a VM host may provide the nodes themselves.
**Depth:** Junior: kernel versus guest OS. Middle: trade-offs. Senior: trust boundaries and tenancy.
**Pitfalls / follow-up:** Container sharing of a kernel means kernel vulnerabilities can affect all containers on a node.

## 3. Dockerfile
A Dockerfile is an ordered recipe for building a reproducible image. Instructions copy files, run build commands, set environment, expose metadata, and define the default runtime. Cache behavior depends on instruction order, so stable layers should precede frequently changing files. Final image size and security depend on base image and which build artifacts remain.
**Mechanism / trade-off:** Copy dependencies and source separately to reuse cached layers.
**Depth:** Junior: image recipe. Middle: caching and size. Senior: reproducibility and supply chain.
**Pitfalls / follow-up:** Secrets in build arguments or layers can remain in the image even when removed later.

## 4. Main Dockerfile instructions
`FROM` chooses a base, `RUN` executes build commands, `COPY`/`ADD` add files, `WORKDIR` sets directory, `ENV` defines environment, `EXPOSE` documents ports, `USER` changes runtime user, and `CMD`/`ENTRYPOINT` define execution. `ADD` has extra archive and URL behavior, so `COPY` is usually simpler. Instructions determine both cache and runtime security. The Dockerfile should end with a non-root execution context when the application permits it.
**Mechanism / trade-off:** Multi-stage build separates compilation dependencies from runtime dependencies.
**Depth:** Junior: name instructions. Middle: write secure Dockerfile. Senior: provenance and reproducible builds.
**Pitfalls / follow-up:** `EXPOSE` is documentation; it does not publish a port by itself.

## 5. CMD vs ENTRYPOINT
`ENTRYPOINT` defines the primary executable and `CMD` supplies default arguments or command data. Combining both allows a fixed executable with overridable arguments, while a Dockerfile with only `CMD` lets the runtime replace the whole command. Kubernetes `command`/`args` can further override them. Shell and exec forms affect signal handling and process identity.
**Mechanism / example:** ENTRYPOINT `java`; CMD `-jar app.jar` becomes a Java process with default arguments.
**Depth:** Junior: executable versus default. Middle: exec form. Senior: signals and PID 1.
**Pitfalls / follow-up:** Shell form can add a wrapper process and interfere with signal forwarding.

## 6. Multi-stage build
Multi-stage builds use one build stage for compilation and another minimal stage for runtime. Build tools and source artifacts do not need to enter the final image, reducing size and vulnerability surface. Each stage can have a distinct base and purpose. The final `COPY --from` includes only required binaries and resources.
**Mechanism / example:** Build with Maven/JDK, then copy the JAR into a slim JRE image.
**Depth:** Junior: smaller runtime. Middle: stage copying. Senior: reproducible, minimal, and signed images.
**Pitfalls / follow-up:** A minimal JRE or distroless image can remove debugging tools needed during incidents.

## 7. Docker Compose
Docker Compose declares a local or development multi-container application with services, networks, volumes, environment, and dependencies. It simplifies starting databases, caches, and applications together. It is not a Kubernetes control plane and is less suitable for production orchestration. Compose files should be versioned and secret handling should avoid checked-in credentials.
**Mechanism / trade-off:** One service dependency can start before its database is ready, so applications need startup retries.
**Depth:** Junior: local container stack. Middle: healthchecks and volumes. Senior: environment parity and production limits.
**Pitfalls / follow-up:** `depends_on` only orders startup, not readiness.

## 8. Kubernetes
Kubernetes schedules containers, maintains desired replica state, provides service discovery, and manages configuration and storage abstractions. It automates rollout and healing when Pods and nodes fail. It does not make application dependencies, data consistency, or probes correct. Cluster operations require resource, security, and failure-domain planning.
**Mechanism / trade-off:** Deployments create replicas and services route them; controllers reconcile desired and observed state.
**Depth:** Junior: scheduling and scaling. Middle: Deployment/Service/Config. Senior: control plane, limits, and topology.
**Pitfalls / follow-up:** Kubernetes may keep restarting an app that exits without its liveness probe detecting the true root cause.

## 9. Pod
A Pod is the smallest Kubernetes deployment unit and contains one or more tightly coupled containers. Containers in a Pod share network namespace and storage volumes and have a shared lifecycle. Sidecars are suitable for proxy or logging functions that need the same network context. Most applications use one application container per Pod for independent scaling.
**Mechanism / trade-off:** Pods get ephemeral IPs and should not be addressed directly.
**Depth:** Junior: co-located containers. Middle: shared network and volumes. Senior: lifecycle and scheduling constraints.
**Pitfalls / follow-up:** Designing normal application replicas as multiple containers can couple scaling and restart behavior.

## 10. Node
A Node is a worker machine running kubelet and a container runtime and exposing CPU, memory, storage, and network capacity to the cluster. Kubernetes schedules Pods onto nodes that satisfy requests and constraints. Node loss or pressure can evict or disrupt workloads. Node affinity and topology spread can control placement for resilience.
**Mechanism / trade-off:** Resource requests influence scheduling, while limits influence runtime constraints.
**Depth:** Junior: worker machine. Middle: capacity and taints. Senior: topology and failure domains.
**Pitfalls / follow-up:** CPU limits can throttle, and memory limits can terminate Pods through OOM kills.

## 11. Service
A Kubernetes Service is a stable virtual endpoint and load-balancing abstraction for selected Pods. It maintains endpoints based on label selectors and health. ClusterIP is internal, NodePort exposes a node port, and LoadBalancer integrates cloud balancing. Services do not make stateful, non-HTTP dependencies correct by themselves.
**Mechanism / trade-off:** DNS and kube-proxy or CNI routing deliver traffic to endpoints.
**Depth:** Junior: stable network endpoint. Middle: types and selectors. Senior: topology and service mesh trade-offs.
**Pitfalls / follow-up:** A Service with no ready endpoints may resolve but have no usable Pods.

## 12. Service types
ClusterIP exposes a Service only within the cluster, NodePort allocates node-level ports, and LoadBalancer asks an infrastructure provider for an external balancer. ExternalName can map to a DNS name, while Ingress is an HTTP routing layer in front of Services. The correct exposure depends on internal/external, protocol, and platform requirements.
**Mechanism / trade-off:** ClusterIP plus Ingress is common for external HTTP while NodePort is useful for legacy or constrained environments.
**Depth:** Junior: exposure scope. Middle: Service versus Ingress. Senior: multi-network and cloud controls.
**Pitfalls / follow-up:** LoadBalancer cost and NodePort security can become operational risks.

## 13. ReplicaSet
A ReplicaSet maintains the desired count of matching Pod replicas. Deployments create and manage ReplicaSets to support rolling updates and rollbacks. It adds and removes Pods when observed state differs from desired state. It does not scale data or application logic automatically.
**Mechanism / example:** Desired replicas=3 ensures one ReplicaSet keeps three matching Pods running.
**Depth:** Junior: replica count. Middle: Deployment/ReplicaSet. Senior: rollout ownership.
**Pitfalls / follow-up:** Matching too broad or too narrow a label selector can create wrong-scale behavior.

## 14. Scaling
Scaling changes replica count or resource allocation based on demand. Horizontal scaling adds Pods and is suitable for stateless work; vertical scaling changes CPU/memory; HPA can react to metrics. Scaling is bounded by database, cache, downstream, and cluster capacity. It should include cooldown and minimum/maximum settings.
**Mechanism / trade-off:** HPA scales replicas when average utilization or custom metrics exceed target.
**Depth:** Junior: manual/HPA. Middle: resource requests. Senior: predictive and bottleneck scaling.
**Pitfalls / follow-up:** HPA cannot scale below one and does not account for downstream capacity.

## 15. HPA
The Horizontal Pod Autoscaler reads metrics and adjusts a Deployment or ReplicaSet replica count. CPU and memory metrics are common, but custom queue depth or latency metrics can better model demand. HPA needs resource requests and metric stability to scale predictably. It may oscillate without cool-down and scaling limits.
**Mechanism / example:** Scale from 2 to 20 when HTTP requests per second exceed a target.
**Depth:** Junior: replica autoscaling. Middle: metrics and requests. Senior: queue-based scaling and KEDA.
**Pitfalls / follow-up:** Scaling based on a dependency bottleneck can overload it more.

## 16. ConfigMap vs Secret
ConfigMaps store non-sensitive configuration as key/value or files, while Secrets store sensitive values and receive stricter Kubernetes access controls. Secrets are not automatically encrypted at rest unless the cluster is configured and may remain visible to Pods and administrators. Both can be mounted or injected as environment variables. External secret managers are often safer for rotation and auditing.
**Mechanism / trade-off:** Mount database configuration from a Secret and feature flags from a ConfigMap.
**Depth:** Junior: sensitive versus non-sensitive. Middle: mounts and environment. Senior: encryption and rotation.
**Pitfalls / follow-up:** Environment variables can be visible in process metadata and Pod specifications.

## 17. Liveness probe
A liveness probe tells Kubernetes whether the container process is alive enough to continue. Failure usually triggers a container restart. The endpoint must detect a non-recoverable runtime state and avoid false positives or expensive work. Liveness does not remove traffic from an otherwise alive but overloaded Pod.
**Mechanism / example:** `/livez` checks internal watchdog state without a database dependency.
**Depth:** Junior: restart. Middle: timeouts and thresholds. Senior: failure-domain safety.
**Pitfalls / follow-up:** A liveness probe that calls external systems can restart healthy processes during dependency outages.

## 18. Readiness probe
A readiness probe tells Kubernetes whether a Pod should receive traffic. Failure removes its endpoints without necessarily restarting the container. It is appropriate for startup, dependency capacity, and temporary overload. Readiness should reflect whether the application can serve useful requests.
**Mechanism / example:** `/readyz` becomes true after warming caches and database connectivity is available.
**Depth:** Junior: traffic removal. Middle: startup and dependency. Senior: graceful degradation.
**Pitfalls / follow-up:** Readiness based on one dependency can remove an otherwise usable Pod from the endpoints.

## 19. Why health checks
Health checks automate recovery and routing by distinguishing live processes, ready services, and startup state. They reduce downtime by removing or restarting bad instances. They must be designed around failure semantics and local/remote dependencies. Poor probes can create thundering restarts or false service availability.
**Mechanism / trade-off:** Liveness, readiness, and startup probes serve different lifecycle decisions.
**Depth:** Junior: automated health. Middle: probe design. Senior: probe budget and dependency policy.
**Pitfalls / follow-up:** An HTTP 200 from a health endpoint does not prove end-to-end correctness.

## 20. Ingress
Ingress is an API object that routes external HTTP/S traffic to Services using hosts, paths, and TLS rules. An Ingress controller implements the routing behavior and load balancing. It can add authentication, rate limiting, and rewrites depending on implementation. Ingress is commonly used for north-south web traffic rather than arbitrary TCP protocols.
**Mechanism / trade-off:** `Host: api.example.com` routes to an API gateway Service over ClusterIP.
**Depth:** Junior: HTTP routing. Middle: TLS and host rules. Senior: ingress controller and gateway design.
**Pitfalls / follow-up:** Ingress is controller-dependent and does not automatically provide L4 or internal service discovery policy.

## 21. Namespace
A Namespace partitions names and provides a scope for policies, quotas, and organizational ownership. It is not a hard security boundary by itself, because network policy and RBAC must be configured. Namespaces help separate teams, environments, and workloads. Cluster-wide resources remain outside its name scope.
**Mechanism / trade-off:** `dev` and `prod` namespaces isolate resources but still require separate security and network controls.
**Depth:** Junior: logical partition. Middle: quotas and RBAC. Senior: tenancy and policy.
**Pitfalls / follow-up:** Namespace names do not isolate the node, network, or secrets unless policies enforce it.

## 22. Rolling update
A rolling update replaces old Pods gradually while new Pods become ready according to surge and availability settings. It minimizes downtime and allows rollback. Readiness gates traffic to only healthy replacements. The application must support mixed old/new versions during rollout.
**Mechanism / example:** Replace 100 Pods in batches while `maxUnavailable=10%` and `maxSurge=25%`.
**Depth:** Junior: gradual replacement. Middle: rollout settings. Senior: compatibility and rollback.
**Pitfalls / follow-up:** Database schema changes and event consumers may require forward/backward compatibility.

## 23. StatefulSet
A StatefulSet gives Pods stable identity, ordered startup/shutdown, and persistent-volume claims. It is useful for databases or systems that require stable peers, but Kubernetes does not automatically make every data system highly available. Stateful workloads need storage, backup, and quorum planning. Stateless Deployments are simpler for application replicas.
**Mechanism / trade-off:** Stable names like `db-0`, `db-1` help identity, but data replication and failover remain application responsibilities.
**Depth:** Junior: stable stateful identity. Middle: PVC and ordering. Senior: storage, quorum, and backup.
**Pitfalls / follow-up:** StatefulSet alone does not provide database replication or disaster recovery.

## 24. Monitor Kubernetes
Kubernetes monitoring collects cluster, node, Pod, container, application, event, and workload metrics. Logs and traces help correlate symptoms, while resource and event data explain scheduling or restart behavior. Alerts should be tied to actionable SLOs and include runbooks. Prometheus/Grafana and central logging are common tools.
**Mechanism / trade-off:** Monitor CPU throttling and memory limits alongside HTTP and database latency.
**Depth:** Junior: collect metrics and logs. Middle: dashboards and alerts. Senior: SLO and capacity planning.
**Pitfalls / follow-up:** Pod restart count alone does not reveal whether readiness, liveness, or application startup caused the failure.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
