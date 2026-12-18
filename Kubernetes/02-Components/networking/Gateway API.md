---
tags:
  - kubernetes/networking
  - kubernetes/gateway-api
  - concept
type: concept
component: networking
---
# Gateway API

The Gateway API is a more expressive, role-oriented way to configure traffic routing in Kubernetes. It addresses limitations of the traditional Ingress API.

## Why Gateway API?

Traditional Ingress covers common HTTP routing, but advanced needs are harder to model:

- TCP and UDP routing.
- More expressive traffic matching.
- Traffic splitting and canary deployments.
- Clear separation between infrastructure operators and application developers.
- More standardized extension points.

## Resource model

Instead of putting all routing configuration into one Ingress resource, Gateway API separates infrastructure from application routing.

| Resource | Scope / role | Purpose |
| --- | --- | --- |
| **GatewayClass** | Cluster-scoped | Defines the controller implementation responsible for managing Gateways. |
| **Gateway** | Infrastructure | Defines listeners, ports, protocols, hostnames, and TLS configuration. |
| **HTTPRoute** | Application routing | Defines hostname/path matching and backend routing. |
| **GRPCRoute / TCPRoute / TLSRoute / UDPRoute** | Application routing | Protocol-specific routing beyond plain HTTP (support depends on implementation). |

Key idea: an infrastructure team can manage the Gateway, while application teams manage their own Routes.

```mermaid
flowchart TD
    GC["GatewayClass"] --> G["Gateway"]
    G --> HR1["HTTPRoute: frontend"]
    G --> HR2["HTTPRoute: API"]
    HR1 --> S1["frontend Service"]
    HR2 --> S2["backend Service"]
    S1 --> P1["Frontend Pods"]
    S2 --> P2["Backend Pods"]
```

## Example (Traefik)

### Gateway

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: traefik-gateway
  namespace: traefik
spec:
  gatewayClassName: traefik
  listeners:
  - name: web
    port: 8000
    protocol: HTTP
    allowedRoutes:
      namespaces:
        from: All
```

Example status (address assigned by the controller/load balancer):

```yaml
status:
  addresses:
  - type: IPAddress
    value: 172.22.255.200
```

### HTTPRoutes (replacing Ingress)

Backend route (`backend.local` -> `backend` Service):

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: backend-route
  namespace: default
spec:
  parentRefs:
    - name: traefik-gateway
      namespace: traefik
      sectionName: web
  hostnames:
    - backend.local
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: backend
          port: 80
```

Frontend route (`frontend.local` -> `frontend` Service):

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: frontend-route
  namespace: default
spec:
  parentRefs:
    - name: traefik-gateway
      namespace: traefik
      sectionName: web
  hostnames:
    - frontend.local
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: frontend
          port: 80
```

Now requests matching `backend.local` are routed to the `backend` Service, and `frontend.local` to the `frontend` Service.

## Related

- [[Ingress Controller and Gateway API]]
- [[Ingress hostname routing example]]
- [[Services]]
- [[Kubernetes Networking]]
