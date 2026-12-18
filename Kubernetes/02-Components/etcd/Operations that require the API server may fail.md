The Kubernetes API server has mechanisms that can allow some operations to continue even when ETCD loses quorum.

Kubernetes API server uses several caching mechanisms.

![[Screenshot 1405-09-22 at 1.37.19 AM.png]]


When ETCD loses quorum:

- The API server may continue serving cached GET and LIST requests.
- Some requests may require a direct read from ETCD and fail.
- Writes cannot be committed because ETCD cannot achieve quorum.

Some Kubernetes API operations communicate directly with kubelets rather than retrieving everything from ETCD.

Examples:

| Operation              | Destination                 |
| ---------------------- | --------------------------- |
| `kubectl get pods`     | API server / watch cache    |
| `kubectl get nodes`    | API server / watch cache    |
| `kubectl logs`         | API server → kubelet        |
| `kubectl exec`         | API server → kubelet        |
| `kubectl attach`       | API server → kubelet        |
| `kubectl port-forward` | API server → kubelet        |
| `kubectl top pods`     | API server → Metrics Server |