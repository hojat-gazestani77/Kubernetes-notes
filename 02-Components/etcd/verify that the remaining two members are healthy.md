
- Both surviving members are healthy.
- There is exactly one leader.
- Both members agree on the cluster ID.
- Their Raft indexes are progressing.
- There are no unexpected alarms.


```bash
ETCDCTL_API=3 etcdctl \
  --endpoints=https://master-2:2379,https://master-3:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  endpoint health
```

inspect the cluster membership:

```bash
etcdctl member list -w table
```

check endpoint status:

```bash
etcdctl endpoint status -w table
```


