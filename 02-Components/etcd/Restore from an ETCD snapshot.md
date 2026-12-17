---
tags:
  - kubernetes/etcd
  - runbook
type: runbook
component: etcd
scenario: restore etcd from snapshot
severity: critical
---
# Restore from an ETCD snapshot

Use this when ETCD quorum cannot be recovered and you must restore cluster state from a known-good snapshot.

> [!warning]
> Never simply delete ETCD data directories or arbitrarily remove failed members while trying to recover a cluster that has lost quorum. Restore all members from the **same** snapshot with consistent cluster configuration.

## Prerequisites

- A known-good ETCD snapshot (or access to a surviving member to take one).
- ETCD certificates and endpoints for `etcdctl`/`etcdutl`.
- The restore plan for member names, peer URLs, data dirs, and a new `--initial-cluster-token`.

## Step 1 — Take a snapshot from a healthy member

```bash
ETCDCTL_API=3 etcdctl snapshot save snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

## Step 2 — Restore the snapshot (repeat per member)

Run on each ETCD member, changing the member name, peer URL, advertise URL, and data directory as appropriate.

```bash
etcdutl snapshot restore snapshot.db \
  --name=etcd-1 \
  --initial-cluster="etcd-1=https://192.168.1.101:2380,etcd-2=https://192.168.1.102:2380,etcd-3=https://192.168.1.103:2380" \
  --initial-advertise-peer-urls=https://192.168.1.101:2380 \
  --initial-cluster-token=etcd-recovery-2026 \
  --data-dir=/var/lib/etcd
```

Repeat for `etcd-2` and `etcd-3` with their own names/URLs/data dirs. All three members must be restored from the same snapshot.

## Step 3 — Start ETCD members and verify

Start all three ETCD members, then verify:

```bash
etcdctl member list -w table
etcdctl endpoint health --cluster
```

## Step 4 — Verify Kubernetes control plane

- Ensure API servers can communicate with ETCD.
- Verify Kubernetes API functionality.
- Check nodes, pods, deployments, and critical workloads.

```bash
kubectl get --raw='/readyz?verbose'
kubectl get nodes
kubectl get pods -A
```

## Related

- [[Recover the ETCD cluster]]
- [[Check ETCD cluster health]]
- [[Kubernetes two ETCD node failed]]
- [[ETCD]]