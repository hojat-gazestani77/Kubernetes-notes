
## **Why do we need ClusterIP?**

Imagine you have a Deployment with three replicas:

- Pod A: `10.244.1.10`
- Pod B: `10.244.2.10`
- Pod C: `10.244.3.10`

These Pods are ephemeral. They can be deleted, recreated or moved to other nodes. Their IP addresses can change.

If another application connects directly to Pod A, what happens when Pod A is replaced?

The application might lose connectivity.

**A Kubernetes Service provides a stable virtual IP address and DNS name for accessing a group of Pods.**

```mermaid

flowchart TB
    APP["Frontend Application"]

    SVC["Backend Service<br/>ClusterIP: 10.96.0.10"]

    APP --> SVC

    SVC --> P1["Backend Pod A<br/>10.244.1.10"]
    SVC --> P2["Backend Pod B<br/>10.244.2.10"]
    SVC --> P3["Backend Pod C<br/>10.244.3.10"]

    style SVC fill:#dbeafe,stroke:#2563eb,color:#1e40af

```

The Service IP remains stable even when the underlying Pods change.

**ClusterIP**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend
spec:
  selector:
    app: hello
    tier: frontend
  ports:
  - protocol: "TCP"
    port: 80
    targetPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  selector:
    app: hello
    tier: backend
  ports:
  - protocol: TCP
    port: 80
    targetPort: http
```

Explanation:

- `port`: Port exposed by the Service.
- `targetPort`: Port on the application container.
- `selector`: Identifies the Pods receiving traffic.
- `ClusterIP`: Internal virtual IP assigned automatically.

Other Pods can access the application using:

```
curl http://backend:80
```

Or:

```
curl http://backend.default.svc.cluster.local
```


