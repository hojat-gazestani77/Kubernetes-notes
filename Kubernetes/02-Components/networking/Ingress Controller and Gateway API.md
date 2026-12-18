---
tags:
  - kubernetes/networking
  - kubernetes/ingress
  - kubernetes/gateway-api
  - concept
type: concept
component: networking
---
# Ingress Controller and Gateway API

## Problem

Imagine hosting three applications:

- `frontend.example.com`
- `api.example.com`
- `dashboard.example.com`

You want one entry point and routing to different Services based on hostname or URL path.

## Architecture

```mermaid
flowchart TD
    U["Internet / Client"] --> DNS["Public DNS"]
    DNS --> LB["External Load Balancer"]
    LB --> IC["Ingress Controller"]
    IC --> S1["frontend Service"]
    IC --> S2["api Service"]
    IC --> S3["dashboard Service"]
    S1 --> P1["Frontend Pods"]
    S2 --> P2["API Pods"]
    S3 --> P3["Dashboard Pods"]
```

Request path:

1. Client resolves `api.example.com` through public DNS.
2. Public DNS returns the external IP address of your load balancer.
3. The load balancer forwards traffic to the Ingress Controller.
4. The controller inspects the HTTP hostname and path.
5. It selects the matching Kubernetes Service.
6. The Service dataplane forwards traffic to a backend Pod.

> [!important]
> An Ingress resource by itself does not handle traffic. You need an Ingress Controller that watches the resource and configures a proxy or load balancer.

Common Ingress controllers:

- NGINX Ingress Controller
- Traefik
- HAProxy
- Contour

## Related

- [[Ingress hostname routing example]]
- [[Gateway API]]
- [[Services]]
- [[LoadBalancer]]
- [[Kubernetes Networking]]
