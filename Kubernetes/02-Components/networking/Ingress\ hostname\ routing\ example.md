---
tags:
  - kubernetes/networking
  - kubernetes/ingress
  - example
type: example
component: networking
---
# Ingress hostname routing example

Example: route requests for two hostnames to two Services in the same namespace.

## Services

| Service | Namespace | Port |
| --- | --- | --- |
| frontend | production | 80 |
| backend | production | 8080 |

## Ingress resource

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: production-ingress
  namespace: default
spec:
  ingressClassName: traefik
  rules:
    - host: frontend.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80

    - host: backend.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: backend
                port:
                  number: 80
```

- Requests to `frontend.local` go to the `frontend` Service.
- Requests to `backend.local` go to the `backend` Service.
- Both Services are in the same namespace as the Ingress.

## Path matching

Ingress supports three path types:

| Path type | Behavior |
| --- | --- |
| `Exact` | Matches the exact path |
| `Prefix` | Matches a path prefix, using path elements |
| `ImplementationSpecific` | Matching behavior is defined by the controller |

For example, a `Prefix` rule for `/api` can match `/api`, `/api/users`, and `/api/v1/orders`.

## TLS termination

Create a TLS Secret:

```bash
kubectl -n production create secret tls example-tls \
  --cert=fullchain.pem \
  --key=privkey.pem
```

Reference it in the Ingress:

```yaml
spec:
  ingressClassName: traefik
  tls:
    - hosts:
        - backend.local
        - frontend.local
      secretName: example-tls
```

Traffic flow:

```text
Client
  |
  | HTTPS
  v
Ingress Controller
  |
  | HTTP or HTTPS, depending on backend configuration
  v
Kubernetes Service
  |
  v
Backend Pod
```

> [!note]
> TLS termination and backend encryption are separate decisions. If you need encryption from the Ingress Controller to the application, configure HTTPS (or another encrypted connection) on that leg too.

## Related

- [[Ingress Controller and Gateway API]]
- [[Gateway API]]
- [[Services]]
- [[ClusterIP]]
