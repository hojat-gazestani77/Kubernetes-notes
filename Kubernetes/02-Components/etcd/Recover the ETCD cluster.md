Do not run `kubeadm reset` on the surviving master as your first recovery step. You need to preserve its existing certificates, configuration, and ETCD data.

**1. Stop the API servers before restoring ETCD**

On the surviving master:

```bash
mkdir -p /root/k8s-recovery/manifests

mv /etc/kubernetes/manifests/kube-apiserver.yaml \
   /root/k8s-recovery/manifests/
```

Because kubelet watches `/etc/kubernetes/manifests`, moving the manifest causes it to stop the API server static pod.

Do not move the ETCD manifest yet; need to use the remaining ETCD member to obtain your snapshot if possible.

Sop the API servers on any other control-plane instances that are still running.

**2. Obtain and verify the snapshot**

On the surviving master, try:

```bsh
ETCDCTL_API=3 etcdctl snapshot save /root/etcd-snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key
```

Verify:

```bash
etcdutl snapshot status /root/etcd-snapshot.db -w table
```