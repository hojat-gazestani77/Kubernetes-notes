If quorum cannot be recovered, restore from a known-good ETCD snapshot.

**Step 1. Take a snapshot from the remaining healthy member.**

```bash
ETCDCTL_API=3 etcdctl snapshot save snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

Step 2. Restore the snapshot.

```bash
etcdutl snapshot restore snapshot.db \
  --name=etcd-1 \
  --initial-cluster="etcd-1=https://192.168.1.101:2380,etcd-2=https://192.168.1.102:2380,etcd-3=https://192.168.1.103:2380" \
  --initial-advertise-peer-urls=https://192.168.1.101:2380 \
  --initial-cluster-token=etcd-recovery-2026 \
  --data-dir=/var/lib/etcd
```

Repeat on ETCD-2 and ETCD-3, changing the member name, peer URL, and data directory as appropriate.

All three members must be restored from the same snapshot with consistent cluster configuration.

- Start the restored ETCD cluster.
- Verify quorum and endpoint health.
- Ensure API servers can communicate with ETCD.
- Verify Kubernetes API functionality.
- Check nodes, pods, deployments, and critical workloads.

**Important:** Never simply delete ETCD data directories or arbitrarily remove failed members while trying to recover a cluster that has lost quorum.

Step 3. Start all three ETCD members.

```bash
etcdctl member list -w table

etcdctl endpoint health --cluster
```

