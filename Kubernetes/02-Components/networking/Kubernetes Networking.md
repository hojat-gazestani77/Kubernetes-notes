---
tags:
  - kubernetes/networking
  - moc
type: moc
component: networking
---
# Kubernetes Networking

## Kubernetes networking model

Four fundamental requirements:

1. Every Pod gets its own IP address.
2. Pods can communicate with other Pods without NAT in the normal cluster networking model.
3. Containers within the same Pod share the same network namespace and IP address.
4. Services provide stable networking endpoints for accessing a group of Pods.


**The architecture**

```mermaid

flowchart TB
    subgraph NODE1["Worker Node 1"]
        P1["Pod A<br/>10.244.1.10"]
        P2["Pod B<br/>10.244.1.11"]
        C1["CNI Plugin"]
    end

    subgraph NODE2["Worker Node 2"]
        P3["Pod C<br/>10.244.2.10"]
        P4["Pod D<br/>10.244.2.11"]
        C2["CNI Plugin"]
    end

    P1 <-->|"Pod-to-Pod"| P3
    P2 <-->|"Pod-to-Pod"| P4

    C1 <-->|"Overlay / Routing"| C2

    S["Kubernetes Service"]
    S --> P1
    S --> P2

```

**2. CNI — Container Network Interface**

When Kubernetes creates a Pod, the container runtime needs a network interface configured for that Pod.

The CNI plugin handles network attachment and IP configuration.

Typical responsibilities include:

- Allocating Pod IP addresses.
- Creating virtual network interfaces.
- Connecting Pods to the node network.
- Configuring routes.
- Implementing network policies, depending on the plugin.

Popular CNI implementations:

**Calico**
Uses routing (BGP) or overlay networking and supports NetworkPolicy.
*Common in enterprise Kubernetes environments.*

**Cilium**
Uses eBPF for networking, security policies and observability.
*Important for modern cloud-native platforms.*


## **3. Pod-to-Pod communication**

Consider two Pods on different workers.

- Pod A: `10.244.1.10`
- Pod B: `10.244.2.10`

When Pod A sends a packet to Pod B, the cluster networking implementation must deliver it to the correct worker.

There are two common approaches.

**Overlay networking**

The original Pod packet is encapsulated inside another packet, which travels across the underlying network.

Examples: VXLAN and Geneve.

**Native routing**

The underlying network knows how to route Pod CIDRs between nodes.

For example, Calico can use BGP to distribute routes.

```mermaid

flowchart LR
    A["Pod A<br/>10.244.1.10"]
    V1["Node 1<br/>CNI"]
    NET["Physical Network"]
    V2["Node 2<br/>CNI"]
    B["Pod B<br/>10.244.2.10"]

    A --> V1 --> NET --> V2 --> B

```


## Kubernetes networking topics

| Topic | Notes |
| --- | --- |
| CNI / Pod networking | [[How Pod networking is configured]] (Pod IP allocation, routes, overlay) |
| Services | [[Services]], [[ClusterIP]], [[NodePort]], [[LoadBalancer]], [[ExternalName]] |
| Service data plane | [[kube-proxy]] (iptables, IPVS, eBPF) |
| DNS | [[CoreDNS and Service Discovery]] |
| Traffic management | [[Ingress Controller and Gateway API]], [[Gateway API]], [[Ingress hostname routing example]] |
| Troubleshooting | [[Troubleshoot Service ClusterIP]], [[Troubleshoot CoreDNS]] |
| Security | NetworkPolicy, eBPF/Cilium (to add) |
