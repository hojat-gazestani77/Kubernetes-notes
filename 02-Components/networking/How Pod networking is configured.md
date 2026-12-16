

**pod-to-pod communication works within each worker node, but cross-node communication fails.**

Imagine you have a Kubernetes cluster with three workers.

- Pod A runs on Worker 1.
- Pod B runs on Worker 2.
- Both Pods are healthy.
- Pod A cannot communicate with Pod B.
- Pods on the same worker can communicate successfully.


```mermaid
flowchart LR
    subgraph W1["Worker 1"]
        PA["Pod A<br/>10.244.1.5"]
        VETH1["veth pair"]
        BR1["cni0 / bridge"]
        PA --- VETH1 --- BR1
    end

    subgraph W2["Worker 2"]
        PB["Pod B<br/>10.244.2.7"]
        VETH2["veth pair"]
        BR2["cni0 / bridge"]
        PB --- VETH2 --- BR2
    end



    BR1 -. "❌ Cross-node traffic broken<br/>(CNI overlay / routes / firewall)" .-> BR2
    BR1 -- "✅ Intra-node OK" --> BR1
    BR2 -- "✅ Intra-node OK" --> BR2

    style PA fill:#d4edda,stroke:#28a745
    style PB fill:#d4edda,stroke:#28a745
    style BR1 fill:#fff3cd,stroke:#ffc107
    style BR2 fill:#fff3cd,stroke:#ffc107
```


### **troubleshoot**


- first verify the route to the remote Pod CIDR,
- then capture traffic on the source and destination nodes.
- whether packets are being encapsulated,
- whether they reach the destination,
- whether the problem is routing,
- or overlay transport
- or firewall filtering,
- or decapsulation.

| Layer    | What to investigate                       |
| -------- | ----------------------------------------- |
| Bridge   | `cni0`, bridge membership                 |
| Routing  | Pod CIDR routes on each worker            |
| Overlay  | VXLAN, IP-in-IP, Geneve, depending on CNI |
| Firewall | iptables, nftables, security groups       |
| MTU      | Encapsulation overhead and fragmentation  |
| CNI      | Calico, Cilium configuration              |

```bash
# Check pod interfaces and routes
ip route
ip addr

# Check bridge
bridge link
ip link show cni0

# Check connectivity
ping 10.244.1.5
ping 10.244.2.7

# Check routing to remote pod
ip route get 10.244.2.7

# Check overlay interfaces
ip -d link show

# Check firewall
iptables -L -n -v
nft list ruleset
```


Check Kubernetes:

```bash
kubectl get pods -A -o wide
kubectl get nodes -o wide
kubectl get pods -n kube-system -o wide
kubectl get events -A --sort-by=.lastTimestamp
```


