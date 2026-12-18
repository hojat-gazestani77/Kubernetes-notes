---
tags:
  - kubernetes/etcd
  - runbook
type: runbook
component: etcd
scenario: 1-of-3 etcd nodes failed
severity: high
---
# ETCD: 1 of 3 nodes failed

## Context / assumptions
- 3-member etcd cluster (quorum = 2).
- One member is unavailable; the cluster still has quorum.

## Impact
- Cluster remains operational, but failure tolerance is reduced to zero.
- If another member fails before recovery, quorum is lost (see [[Kubernetes two ETCD node failed]]).

## Immediate assessment
1. [[Check ETCD cluster health]]
2. [[Verify remaining ETCD members are healthy]] and confirm quorum.

## Recovery
1. [[Remove the failed member]]
   - **Important:** a two-member cluster has no failure tolerance. Minimize time in this state.
2. [[Prepare the replacement node]]
3. Add the replacement member and confirm it catches up (see [[Prepare the replacement node]]).

## Verification
- `etcdctl member list -w table` shows 3 healthy members.
- `etcdctl endpoint health` is healthy for all members.
- Kubernetes API is healthy: `kubectl get --raw='/readyz?verbose'`.

## Related
- [[Kubernetes two ETCD node failed]]
- [[Check ETCD cluster health]]