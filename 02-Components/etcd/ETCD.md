---
tags:
  - kubernetes/etcd
  - moc
type: moc
component: etcd
---
# ETCD

Control-plane key-value store for Kubernetes cluster state.

## Runbooks
- [[Kubernetes one ETCD node failed]]
- [[Kubernetes two ETCD node failed]]

## Assessment / operations
- [[Check ETCD cluster health]]
- [[Operations that require the API server may fail]]
- [[Verify remaining ETCD members are healthy]]

## Recovery procedures
- [[Temporary failure]]
- [[Permanent failure]]
- [[Remove the failed member]]
- [[Prepare the replacement node]]
- [[Recover the ETCD cluster]]
- [[Restore from an ETCD snapshot]]

## Deployment modes
- [[ETCD running as static pods]]
- [[ETCD running as systemd services on dedicated VMs]]

## Attachments
- ![[Screenshot 1405-09-22 at 12.56.49 AM.png]]
- ![[Screenshot 1405-09-22 at 1.37.19 AM.png]]
