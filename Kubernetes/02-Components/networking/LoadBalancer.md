
```mermaid

flowchart TB
    U["Internet"]
    LB["External Load Balancer<br/>2.184.7.40"]
    S["Kubernetes Service"]
    P1["Pod A"]
    P2["Pod B"]

    U --> LB --> S
    S --> P1
    S --> P2


```

Exposes a Service through an external load balancer.

In bare-metal environments, solutions such as MetalLB can provide external LoadBalancer IPs.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: traefik
spec:
  type: LoadBalancer
  selector:
    app: traefik
  ports:
  - name: web
    nodePort: 32491
    port: 80
    protocol: TCP
    targetPort: web
```

