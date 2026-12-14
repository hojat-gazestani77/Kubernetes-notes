---
tags:
  - kubernetes/etcd
  - runbook
type: runbook
component: etcd
scenario: 2-of-3 etcd nodes failed
severity: critical
---
# ETCD: 2 of 3 nodes failed

## Context / assumptions
- 3-member etcd cluster (quorum = 2).
- Scope: control-plane etcd for Kubernetes.

## Impact
- ETCD cannot achieve quorum; no new transactions can be committed.
- API server cannot reliably read/write cluster state ([[Operations that require the API server may fail]]).
- Controllers can’t reliably reconcile; new pods can’t be scheduled.
- Existing workloads usually keep running on worker nodes.


![[Screenshot 1405-09-22 at 12.56.49 AM.png]]
**Caption: 2 of 3 ETCD nodes failed**

## Immediate assessment
1. [[Check ETCD cluster health]]
2. Identify which 2 members failed and whether they are recoverable.
3. 
## Recovery decision
### A. Temporary failure
- Follow [[Temporary failure]] (restore node/network/disk/process, rejoin member).

### B. Permanent failure
- Follow [[Permanent failure]].
  - **External etcd (systemd on dedicated VMs):** [[running as systemd services on dedicated VMs]] (link to the actual procedure note).
  - **kubeadm static pods:** [[ETCD running as static pods]]
    1. [[Recover the ETCD cluster]]
    2. Restore normal control-plane operation (verify apiserver/scheduler/controller-manager).



