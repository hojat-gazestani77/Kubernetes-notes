---
tags:
  - kubernetes/networking
  - kubernetes/dns
  - concept
type: concept
component: networking
---
# CoreDNS and Service Discovery

How a Pod discovers another Service by name instead of using an IP address.

## How Kubernetes DNS works

In a frontend Pod, instead of:

```bash
curl http://10.96.120.15:8080
```

use:

```bash
curl http://backend.default.svc.cluster.local:8080
```

Kubernetes provides internal DNS through **CoreDNS**.

```mermaid
flowchart TD
    A["Frontend Pod"] -->|"DNS query: backend.default.svc.cluster.local"| B["kube-dns Service (ClusterIP)"]
    B --> C["CoreDNS Pod"]
    C --> D["Kubernetes plugin"]
    D --> E["Service / Endpoint information"]
    C -->|"DNS response: 10.96.120.15"| A
    A -->|"TCP connection to 10.96.120.15:8080"| F["Service dataplane"]
    F --> G["Backend Pod"]
```

## DNS resolution vs traffic forwarding

There are two separate operations here:

1. **DNS resolution:** CoreDNS translates a Service name into an IP address.
2. **Traffic forwarding:** [[kube-proxy]] or an eBPF dataplane forwards traffic to a backend Pod.

CoreDNS does not proxy the application's TCP connection.

## What happens inside a Pod?

```bash
kubectl exec -it frontend-pod -- cat /etc/resolv.conf
```

Result:

```text
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

Meaning:

| Setting | Purpose |
| --- | --- |
| `nameserver` | Cluster DNS Service IP |
| `search` | DNS suffixes automatically appended to short names |
| `ndots:5` | Names with fewer than five dots may be tried with search suffixes first |

For example:

```bash
curl http://backend:8080
```

DNS can try:

```text
backend.default.svc.cluster.local
```

The fully qualified domain name (FQDN) is:

```text
backend.default.svc.cluster.local
```

Its structure is:

```text
<service>.<namespace>.svc.<cluster-domain>
```

## How CoreDNS resolves Service names

```bash
kubectl -n kube-system get pods -l k8s-app=kube-dns
kubectl -n kube-system get svc kube-dns
```

### Normal ClusterIP Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: default
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - port: 8080
      targetPort: 8080
```

A DNS lookup for `backend.default.svc.cluster.local` returns the Service ClusterIP, not the individual backend Pod IPs.

### Headless Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: database
  namespace: default
spec:
  clusterIP: None
  selector:
    app: database
  ports:
    - port: 5432
```

A headless Service does not have a virtual ClusterIP. DNS returns the IP addresses of its ready endpoints.

This is especially useful for StatefulSets. For example, a StatefulSet Pod might have a stable DNS name:

```text
postgres-0.database.default.svc.cluster.local
```

This lets applications discover individual database instances rather than connecting through one shared Service IP.

## CoreDNS configuration

Inspect the CoreDNS ConfigMap:

```bash
kubectl -n kube-system get configmap coredns -o yaml
```

A simplified Corefile might look like this:

```text
.:53 {
    errors
    health
    ready

    kubernetes cluster.local in-addr.arpa ip6.arpa {
        pods insecure
        fallthrough in-addr.arpa ip6.arpa
    }

    forward . /etc/resolv.conf
    cache 30
    loop
    reload
}
```

Important plugins:

| Plugin | Responsibility |
| --- | --- |
| `kubernetes` | Resolves Kubernetes Service and Pod records |
| `forward` | Forwards external DNS queries to upstream resolvers |
| `cache` | Caches DNS responses |
| `health` | Provides health information |
| `ready` | Reports readiness |
| `loop` | Detects forwarding loops |
| `errors` | Reports DNS errors |

For example, resolving `google.com` is generally handled by the `forward` plugin, while resolving `backend.default.svc.cluster.local` is handled by the `kubernetes` plugin.

## Related

- [[Services]]
- [[ClusterIP]]
- [[kube-proxy]]
- [[Troubleshoot CoreDNS]]
- [[Kubernetes Networking]]
