---
tags:
  - kubernetes/nodes
  - kubernetes/concepts
type: concept
component: node
scenario: worker node partitioned from control plane
severity: high
---
# Worker node partitioned from control plane

## Context

A Kubernetes worker node loses connectivity to the control plane (API server), but the worker node itself keeps running.

```mermaid
flowchart TB
    CP["Control Plane<br/>API Server · Scheduler · Controllers · etcd"]

    CP -. "Connection lost" .-> W1
    CP -->|"Healthy connection"| W2

    subgraph W1["Worker 1 - Disconnected"]
        P1["Pod A"]
        P2["Pod B"]
        N1["Containers continue running"]
        P1 --> N1
        P2 --> N1
    end

    subgraph W2["Worker 2 - Connected"]
        P3["Pod C"]
        P4["Pod D"]
    end

    style W1 fill:#fee2e2,stroke:#dc2626,color:#991b1b
    style W2 fill:#dcfce7,stroke:#16a34a,color:#166534
    style N1 fill:#fef3c7,stroke:#d97706,color:#92400e
```

## What keeps running

- Losing connectivity to the API server does **not** automatically stop containers on the worker.
- The kubelet continues managing local containers, but it cannot report status / renew coordination with the control plane.

## Failure detection timeline

| Event | Approximate timing |
| --- | --- |
| Kubelet renews Node Lease | 10 seconds |
| Control plane detects missing heartbeat | 40 seconds |
| Node becomes `Unknown` / `NotReady` | After detection |
| Default eviction toleration | 300 seconds |

> [!note]
> Timings depend on cluster configuration (lease/heartbeat/eviction settings).

## Replica replacement and duplicate pods

If a Deployment has replicas on the disconnected worker, the control plane may create replacements elsewhere while the original containers are still running.

1. Worker 1 loses connection to the control plane.
2. Its containers continue running.
3. Kubernetes eventually considers Worker 1 unavailable.
4. The Deployment controller creates replacement Pods on Worker 2.
5. Worker 2 runs replacement Pods.
6. Worker 1 reconnects.

```mermaid
flowchart TB
    CP["Control Plane<br/>API Server · Scheduler · etcd"]

    W1["Worker 1<br/>Disconnected"]
    W2["Worker 2<br/>Healthy"]

    CP -. "Connection lost" .-> W1
    CP --> W2

    W1 --> P1["Original Pod 1"]
    W1 --> P2["Original Pod 2"]

    W2 --> P3["Replacement Pod 1"]
    W2 --> P4["Replacement Pod 2"]

    style W1 fill:#fee2e2,stroke:#dc2626,color:#991b1b
    style W2 fill:#dcfce7,stroke:#16a34a,color:#166534
```

When Worker 1 reconnects, Kubernetes reconciles the stale Pods and cleans them up. During the partition window you can temporarily have more running copies than requested.

## Who is responsible

| Component | Responsibility |
| --- | --- |
| Kubelet | Reports node health and manages local containers |
| Node Controller | Detects unavailable nodes |
| Deployment Controller | Ensures the desired number of replicas |
| Scheduler | Assigns newly created Pods to nodes |

## Stateless vs stateful impact

### Stateless application: usually safe

Extra replicas are usually acceptable because requests are independently servable.

```mermaid
flowchart TB
    U["End Users"] --> LB["Load Balancer"]

    LB --> A["Worker 1<br/>Disconnected"]
    LB --> B["Worker 2<br/>Connected"]

    subgraph W1["Worker 1"]
        A --> P1["Application Pod"]
    end

    subgraph W2["Worker 2"]
        B --> P2["Application Pod"]
        B --> P3["Replacement Pod"]
    end

    style W1 fill:#fee2e2,stroke:#dc2626,color:#991b1b
    style W2 fill:#dcfce7,stroke:#16a34a,color:#166534
```

There may be temporary duplicate replicas, but service can continue.

### Stateful application: split-brain risk

If an isolated stateful primary keeps accepting writes while a replacement becomes writable elsewhere, data can diverge.

```mermaid
flowchart TB
    U["End Users"] --> LB["Load Balancer"]

    LB --> P1["Application Pod - Worker 1"]
    LB --> P2["Application Pod - Worker 2"]

    P1 --> DB1["PostgreSQL Primary<br/>Worker 1"]
    P2 --> DB2["PostgreSQL Replacement<br/>Worker 2"]

    DB1 <-->|"No coordination"| DB2

    DB1 --> D1[("Data Volume 1")]
    DB2 --> D2[("Data Volume 2")]

    style DB1 fill:#fee2e2,stroke:#dc2626,color:#991b1b
    style DB2 fill:#fee2e2,stroke:#dc2626,color:#991b1b
```

Example conflict:
1. User A updates an account balance on DB1.
2. User B updates the same account on DB2.
3. Both databases accept writes.
4. Data diverges; after reconnect you have conflicting state.

## Preventing split-brain

| Mechanism | Purpose |
| --- | --- |
| Quorum | Requires a majority to agree |
| Leader election | Ensures only one legitimate leader |
| Fencing | Prevents an old isolated node from accessing shared resources |
| Distributed consensus | Coordinates state changes |
| Replication | Keeps replicas synchronized |

> [!warning]
> Kubernetes alone does not guarantee single-writer safety for a stateful app. StatefulSet identity, PVs, and `ReadWriteOnce` help, but they do not by themselves prevent split-brain. You need application-level coordination and, when needed, storage-level fencing.

## Example: PostgreSQL + Patroni + etcd

Patroni uses a distributed configuration store (DCS), commonly etcd, for leader election/lease.

```mermaid
flowchart TB
    subgraph K8S["Kubernetes Cluster"]
        subgraph W1["Worker 1"]
            P1["PostgreSQL Primary"]
            PT1["Patroni"]
        end
        subgraph W2["Worker 2"]
            P2["PostgreSQL Replica"]
            PT2["Patroni"]
        end
        subgraph W3["Worker 3"]
            P3["PostgreSQL Replica"]
            PT3["Patroni"]
        end
    end

    subgraph ETCD["etcd Cluster"]
        E1["etcd 1"]
        E2["etcd 2"]
        E3["etcd 3"]
    end

    PT1 <-->|"DCS / Leader Lease"| ETCD
    PT2 <-->|"DCS / Leader Lease"| ETCD
    PT3 <-->|"DCS / Leader Lease"| ETCD

    P1 -. "Replication" .-> P2
    P1 -. "Replication" .-> P3

    style P1 fill:#dcfce7,stroke:#16a34a,color:#166534
    style P2 fill:#dbeafe,stroke:#2563eb,color:#1e40af
    style P3 fill:#dbeafe,stroke:#2563eb,color:#1e40af
```

### Partition cases

- **Worker 1 loses Kubernetes API connectivity but can still reach etcd quorum:** Patroni on Worker 1 can keep the leader lease, so PostgreSQL may remain primary. Kubernetes API loss alone does not force DB failover.
- **Worker 1 loses etcd/DCS connectivity (or cannot maintain lease/quorum):** it must demote/fence itself; another node with DCS access can be promoted. The safe design prefers consistency (stop writes on the isolated side) over split-brain.

**Takeaway:** database failover is governed by the DCS/leader-lease and fencing rules, not by Kubernetes node `NotReady` alone.

## Related

- [[Operations that require the API server may fail]]
- [[Kubernetes one ETCD node failed]]
- [[Kubernetes two ETCD node failed]]
- [[Kubernetes-Map]]
