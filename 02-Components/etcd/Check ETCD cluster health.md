Check ETCD health:

```bash
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint health
```

Check member status:

```bash
etcdctl member list -w table
```

Check ETCD logs:

```bash
journalctl -u etcd -n 100 --no-pager
```

For containerized ETCD, inspect the ETCD container logs instead.

```bash
etcdcontainer=$(crictl ps --name etcd --quiet)


crictl logs --tail 100 $etcdcontainer
```

