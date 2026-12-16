following infrastructure:

- Three Kubernetes workers.
- One ClusterIP Service.
- Three backend Pods.
- All Pods are Running.
- You can communicate directly with every Pod IP.
- But connecting to the Service ClusterIP fails.

```mermaid

flowchart TB
    C["Client Pod"]
    S["Backend Service<br/>10.96.0.10"]
    P1["Pod A<br/>10.244.1.10"]
    P2["Pod B<br/>10.244.2.10"]
    P3["Pod C<br/>10.244.3.10"]

    C -. "Service request fails" .-> S
    C -->|"Direct IP works"| P1
    C -->|"Direct IP works"| P2
    C -->|"Direct IP works"| P3

    S --> P1
    S --> P2
    S --> P3

    style S fill:#fee2e2,stroke:#dc2626,color:#991b1b

```



**. Verify the Service**

```
kubectl get svc backend

kubectl describe svc backend
```

**2. Verify EndpointSlices**

```
kubectl get endpointslices \
  -l kubernetes.io/service-name=backend
```

Check whether the expected Pod IPs and ports are present and ready.

**3. Verify Service selectors**

```
kubectl get pods --show-labels
```

A selector mismatch can result in no endpoints.

**4. Check kube-proxy**

```
kubectl -n kube-system get pods -l k8s-app=kube-proxy

kubectl -n kube-system logs <kube-proxy-pod>
```

**5. Inspect networking rules**

```
iptables-save -t nat

ipvsadm -Ln
```

Use the relevant command for the configured data plane. These commands won't necessarily reveal anything useful if your CNI replaces kube-proxy.

**6. Check CNI**

For example, with Cilium:

```
cilium status
cilium service list
```

Also check node routing, firewall rules and connection tracking.