## Kubernetes
separation services & db into different pods -> easy autoscaling and re-deployment

### Autoscaling
Using the built-in Kubernetes Horizontal Pod Autoscaler (HPA), we are able to handle high-load situations by scaling according to the Pods' average CPU usage. While scaling using the Prometheus adapter would offer even further scaling possibilities, it was sadly not possible to do so due to Kubernetes Cluster privilege issues. This would have, for example, enabled scaling of the embedding bride micro service according to the load of the Milvus VectorDB.

## Monitoring
scalable monitoring approaches, self-identifying pods allow differentiation between metrics jobs and pods
alloy: loki, prometheus, node exporter combined 
-> avoid service detection which would require the Prometheus Operator
-> pushes data to centralized Prometheus instance
open telemetry: provide insights in the highly complex inner workings of each microservice