
Exposes a Service through a port on every eligible Kubernetes node.

```mermaid

flowchart TB
    U["External Client"]
    U --> N1["Worker 1<br/>NodePort 30080"]
    N1 --> S["Backend Service"]
    S --> P1["Pod A"]
    S --> P2["Pod B"]
    S --> P3["Pod C"]

```

manifest

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  type: NodePort
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080
```

You can access the application through:

```
curl http://WORKER_IP:30080
```

Default NodePort range:

```
30000-32767
```

This range is configurable.

