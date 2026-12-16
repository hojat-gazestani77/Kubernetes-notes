**How Service traffic is forwarded**

**What actually happens when a Pod connects to a ClusterIP?**

`kube-proxy` watches Services and EndpointSlices and programs networking rules on each node.

**A. iptables mode**

It creates Linux netfilter rules to perform packet forwarding and connection tracking.

```mermaid

flowchart TB
    A["Application Pod"]
    B["Service ClusterIP<br/>10.96.0.10:80"]
    C["iptables rules"]
    D["Backend selection"]
    E["Pod A"]
    F["Pod B"]

    A --> B --> C --> D
    D --> E
    D --> F

```


commands:

```bash
iptables -t nat -L -n -v

iptables-save | grep 10.96.0.10
```

### **B. IPVS mode**

IPVS (IP Virtual Server) uses Linux kernel load-balancing functionality.

It supports different scheduling algorithms, including:

- Round Robin
- Least Connections
- Destination Hashing

```
ipvsadm -Ln
```

**C. eBPF-based networking**

Modern CNI implementations such as Cilium can replace kube-proxy's Service forwarding functionality.

Instead of relying on traditional iptables rules, Cilium uses eBPF programs attached to relevant networking hooks.

Advantages include:

- Efficient packet processing.
    
- Advanced network visibility.
    
- Flexible policy enforcement.
    
- Advanced load balancing.
    

command:

```
cilium status

cilium service list

cilium bpf lb list
```


### **Comparison**

|Feature|iptables|IPVS|eBPF|
|---|---|---|---|
|Technology|Netfilter|Linux IPVS|eBPF|
|Load balancing|Kernel rules|Kernel load balancer|eBPF programs|
|kube-proxy|Yes|Yes, deprecated|Can be replaced|
|Advanced observability|Limited|Limited|Strong|

One important detail: kube-proxy is not responsible for all Kubernetes networking. CNI handles Pod networking, while kube-proxy traditionally handles Service forwarding.