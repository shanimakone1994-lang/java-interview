# Docker and Kubernetes

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. What is a container?

A container packages an application and dependencies in an isolated process environment. It shares a host kernel and is more lightweight than a virtual machine.

## 2. What is a Dockerfile?

A Dockerfile defines image build steps. Use small base images, ordered cache-friendly instructions, non-root users, and multi-stage builds where appropriate.

## 3. What is Docker Compose?

Compose defines and runs a local multi-container application. It is useful for development and integration stacks but is not a full Kubernetes control plane.

## 4. What is a Kubernetes Pod?

A Pod is the smallest deployable set of co-located containers that share network and lifecycle context.

## 5. What is a Service?

A Service provides stable discovery and load-balanced network access to selected Pods. ClusterIP, NodePort, and LoadBalancer differ by exposure scope.

## 6. What is a liveness probe?

It tells Kubernetes whether to restart a container. A liveness check must detect a non-recoverable runtime state and avoid false positives.

## 7. What is a readiness probe?

It tells Kubernetes whether a container can receive traffic. A readiness failure removes endpoints without necessarily restarting the application.

## 8. What is a ConfigMap versus a Secret?

A ConfigMap stores non-sensitive configuration. A Secret stores sensitive values, but Kubernetes storage and exposure still require encryption and access control.

## 9. How does a rolling update work?

A Deployment creates replacement Pods gradually while retiring old ones according to availability and surge settings. Readiness probes ensure traffic reaches healthy Pods.

**Follow-up:** Why can a Kubernetes health probe pass while the application is still unable to serve useful requests?

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
