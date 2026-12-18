---
tags:
  - kubernetes/networking
  - kubernetes/dns
  - troubleshooting
type: troubleshooting
component: networking
---
# Troubleshoot CoreDNS

Application cannot connect to another Service using its DNS name.

> [!tip]
> Start by separating DNS resolution from network connectivity.

## Step 1 — Test DNS resolution

```bash
kubectl exec -it frontend-pod -- \
  nslookup backend.default.svc.cluster.local
```

If the lookup fails, investigate DNS.

## Step 2 — Check the Pod's resolver configuration

```bash
kubectl exec -it frontend-pod -- cat /etc/resolv.conf
```

## Step 3 — Check the DNS Service and EndpointSlices

```bash
kubectl -n kube-system get svc kube-dns

kubectl -n kube-system get endpointslices \
  -l kubernetes.io/service-name=kube-dns
```

If there are no ready CoreDNS endpoints, the DNS Service has nowhere healthy to send queries.

## Step 4 — Check CoreDNS Pods and logs

```bash
kubectl -n kube-system get pods -o wide
kubectl -n kube-system logs deployment/coredns
```

Check for:

- `CrashLoopBackOff` or unavailable replicas.
- Kubernetes API connectivity problems.
- Forwarding failures to upstream DNS servers.
- DNS forwarding loops.
- Configuration errors.

## Step 5 — Check network policies and firewall rules

DNS generally requires both:

- UDP port 53
- TCP port 53

A NetworkPolicy that blocks traffic from application Pods to CoreDNS can break name resolution even when CoreDNS itself is healthy.

## Important DNS policies

Kubernetes supports several DNS policies:

| Policy | Behavior |
| --- | --- |
| `ClusterFirst` | Uses cluster DNS for normal Pod DNS resolution; default for most Pods |
| `Default` | Inherits DNS configuration from the node |
| `None` | Uses explicitly configured `dnsConfig` |
| `ClusterFirstWithHostNet` | Uses cluster DNS for a Pod running with `hostNetwork: true` |

Example:

```yaml
spec:
  dnsPolicy: ClusterFirst
```

For a host-networked Pod:

```yaml
spec:
  hostNetwork: true
  dnsPolicy: ClusterFirstWithHostNet
```

This distinction matters when troubleshooting workloads that run with host networking.

## Troubleshooting scenario

**Production incident**

- Frontend Pod runs on Worker 1.
- Backend Service runs in the `default` namespace.
- Backend Pods are healthy.
- You can connect to the backend using its ClusterIP.
- You cannot resolve `backend.default.svc.cluster.local`.
- Other Pods can resolve the same DNS name successfully.

**Investigation order:**

1. Check `/etc/resolv.conf` inside the affected frontend Pod.
2. Query the `kube-dns` Service IP directly.
3. Check whether CoreDNS has healthy endpoints.
4. Check whether a NetworkPolicy blocks DNS traffic.
5. Check connectivity from Worker 1 to CoreDNS Pods.
6. Inspect CoreDNS logs and upstream forwarding if internal and external DNS both fail.

**Useful distinctions:**

- **DNS lookup fails, but ClusterIP works:** investigate DNS configuration and CoreDNS connectivity.
- **DNS resolves correctly, but ClusterIP connection fails:** investigate Service endpoints and the Service dataplane ([[Troubleshoot Service ClusterIP]]).
- **Internal DNS works, but external DNS fails:** investigate CoreDNS forwarding and upstream resolvers.

## Commands worth remembering

| Purpose | Command |
| --- | --- |
| CoreDNS Pods | `kubectl -n kube-system get pods` |
| DNS Service | `kubectl -n kube-system get svc kube-dns` |
| CoreDNS ConfigMap | `kubectl -n kube-system get cm coredns -o yaml` |
| CoreDNS logs | `kubectl -n kube-system logs deploy/coredns` |
| Pod resolver | `kubectl exec POD -- cat /etc/resolv.conf` |
| Test DNS | `kubectl exec POD -- nslookup kubernetes.default` |
| DNS endpoints | `kubectl -n kube-system get endpointslices -l kubernetes.io/service-name=kube-dns` |

## Example diagnosis

A frontend Pod cannot resolve `backend.default.svc.cluster.local`, but:

- CoreDNS Pods are healthy.
- The `kube-dns` Service has healthy EndpointSlices.
- Other application Pods can resolve the same name.
- The affected frontend Pod can ping the DNS Service ClusterIP.
- UDP/53 traffic from the affected Pod is blocked by a NetworkPolicy.

Diagnosis: cluster-wide CoreDNS failure is unlikely. The affected Pod has a DNS connectivity problem. Inspect its egress policy and CoreDNS ingress policy, then test both UDP and TCP DNS queries.

## Related

- [[CoreDNS and Service Discovery]]
- [[Troubleshoot Service ClusterIP]]
- [[Services]]
- [[Kubernetes Networking]]
