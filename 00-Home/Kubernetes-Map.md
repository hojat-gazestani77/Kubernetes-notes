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
- [[Services]]
- Service types: [[ClusterIP]], [[NodePort]], [[LoadBalancer]], [[ExternalName]]
- [[How Pod networking is configured]]
- [[kube-proxy]]
- Troubleshooting: [[Troubleshoot Service ClusterIP]]

## Areas to add
- Workloads
- Storage
- Operations / troubleshooting
