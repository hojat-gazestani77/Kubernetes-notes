---
tags:
  - kubernetes
  - moc
type: moc
---
# Kubernetes Map

## Concepts
- [[Worker node partitioned from control plane]]


## Components

### etcd
- [[ETCD]]
- Runbooks:
  - [[Kubernetes one ETCD node failed]]
  - [[Kubernetes two ETCD node failed]]
- Key procedures:
  - [[Check ETCD cluster health]]
  - [[Recover the ETCD cluster]]
  - [[Remove the failed member]]
  - [[Prepare the replacement node]]

### Networking
- [[Kubernetes Networking]]
- Runbooks:
  - [[Services]]
  - [[kube-proxy]]
  - [[CoreDNS and Service Discovery]]
  - [[Ingress Controller and Gateway API]]
- Key procedures:
  - Service types: [[ClusterIP]], [[NodePort]], [[LoadBalancer]], [[ExternalName]]
  - [[How Pod networking is configured]]
- Troubleshooting:
  - [[Troubleshoot Service ClusterIP]]
  - [[Troubleshoot CoreDNS]]

## Areas to add
- Workloads
- Storage
- Operations / troubleshooting
