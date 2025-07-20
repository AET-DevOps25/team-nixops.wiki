## Kubernetes

All Kubernetes deployments are managed by one centralized Helm chart, which is split into two namespaces. The default namespace contains all pods required for the operation of this project. The monitoring namespace houses all monitoring infrastructure to observe the state of the pods in the default namespace.

Stateful Kubernetes deployments are separated into service and DB pods. The service pods themselves are therefore "stateless" an can be autoscaled. This also aids easy re-deployment of pods which rely on data in PVCs.

![deployment](https://github.com/user-attachments/assets/9aa67018-4fc5-4dbb-93e2-69ff431ed247)


### Autoscaling
Using the built-in Kubernetes Horizontal Pod Autoscaler (HPA), we are able to handle high-load situations by scaling according to the Pods' average CPU usage. While scaling using the Prometheus adapter would offer even further scaling possibilities, it was sadly not possible to do so due to Kubernetes Cluster privilege issues. This would have, for example, enabled scaling of the embedding bride micro service according to the load of the Milvus VectorDB.

## Monitoring
Since our pods are engineered in a way to handle autoscaling using the HPA, any monitoring approaches must be able to handle these circumstances. We deployed [Grafana Alloy](https://grafana.com/docs/alloy/latest/), the successor to Grafana Promtail, on a per-pod basis to collect telemetry and logs. Alloy is a multi-purpose tool and combines Promtail, Prometheus, Node Exporter,... in one application. The collected data can then be pushed to collector services in the monitoring namespace. This allows for self-identifying pods and aids differentiation between metrics jobs and pods. Using Promtail the regular way would have been difficult in our restricted environment, as we were not able to install the Prometheus Operator due to access right restrictions. Each metric is labelled by job (genai, scraper,...) and environment (pod name), which allows for fine-grained forensics in case of an unknown system failure.

We use Open Telemetry to provide insights in the highly complex inner workings of each micro service. The metrics are collected by Alloy and forwarded to Prometheus. Alerts are triggered by Grafana and sent to the alerts topic using [ntfy](https://github.com/binwiederhier/ntfy).

## Deployments

Initial provisioning is handled by terraform:
- We create modules to easily switch out providers in an attempt to prevent "vendor lock-in".
- We also provision admin access with a separate module.
- terraform generates persistent files to hand of continuous deployment to nix

Continuous deployment is handled by nix:
- Nix can rebuild infra-structure reproducibly (if it runs, it runs forever)
- Nix pins dependencies in commits, reverting the configuration truly reverts the state of infrastructure.
- Nix also allows us to define reproducible integration tests.

## Developement Shells:

We use devenv, a nix based tool, to create reproducible cross-plattform developement environments.

Cross-plattform referst to plattforms supported by nix itself.

The developement shell may:
- Expose scripts and programs in path.
- Automatically run tasks.
- Set environment variables

## Testing

We use integrated tools for any kind of testing.

### Unit tests
**Kotlin**:\
All Kotlin projects utilize JUnit tests started by gradle. Some of these tests related to OpenAPI may be automatically generated at build-time.

**Python**:\
All Python projects utilize Pytest. These are explicitly run at the nix build process and thus also neatly integrated into our CI.

### Integration test

Integration tests are all handled by Nix. This includes:
- Testing modules for infrastructure
- Deploying main to our test server
- Running scripted integration tests using NixosTest and Python

## Continuous Integration/Deployment

All tests and deployments are orchestrated using GitHub actions.
Our main pipeline can be summarized as.

Build microservices → Deploy to test server → Integration tests → Check for new versions → Deploy to staging

In this pipeline, docker images will be released as latest or with versions when applicable.
