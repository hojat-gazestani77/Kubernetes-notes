if Master-1 is permanently lost, remove its old membership from the cluster.

identify its member ID:

```bash
etcdctl member list -w table
```

remove it:

```bash
etcdctl member remove <OLD_MEMBER_ID>
```

Because etcd maintains an explicit membership configuration. The failed member still exists in that configuration even though its server is unavailable.

Removing it updates the cluster membership from three members to two.

At this point:

- Master-2: Healthy
- Master-3: Healthy
- Cluster membership: Two members
- Quorum: Two members