Provision a clean Master-1 server.

- Network connectivity between all etcd members.
- TCP ports 2379 and 2380.
- Correct DNS resolution and advertised IP addresses.
- TLS certificates and SANs.
- Compatible etcd version.
- Sufficient disk performance and storage capacity.
- Correct time synchronization.

1. **Add the replacement member**

```bash
etcdctl member add master-1 \
  --peer-urls=https://master-1:2380 \
  --learner
```

A learner receives replicated data but does not vote in Raft elections.

This is important because adding a voting member immediately increases the cluster's quorum requirement.

For example, increasing membership from two to three voting members changes the quorum from two to two, but the new member must be caught up before promotion.

Next, configure etcd on Master-1 using the cluster configuration returned by `member add`.

```bsh
ETCD_NAME: master-1
ETCD_INITIAL_CLUSTER: master-2=https://master-2:2380,master-3=https://master-3:2380,master-1=https://master-1:2380
ETCD_INITIAL_CLUSTER_STATE: existing
ETCD_INITIAL_ADVERTISE_PEER_URLS: https://master-1:2380
```

2. **Wait for synchronization and promote the learner**

verify that the new member has caught up with the leader.

```bash
etcdctl endpoint status -w table
```

etcdctl endpoint status -w table

```bash
etcdctl endpoint status -w table
```

3. **Validate the recovery**

```bash
etcdctl endpoint health
```

```bash
etcdctl endpoint status -w table
```

```bash
etcdctl member list -w table
```

```bash
etcdctl alarm list
```

4. **verify Kubernetes API health:**

```bash
kubectl get nodes
kubectl get pods -A
kubectl get --raw='/readyz?verbose'
```
