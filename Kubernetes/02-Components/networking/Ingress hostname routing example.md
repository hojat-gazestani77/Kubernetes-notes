
Suppose these two Services:

|Service|Namespace|Port|
|---|---|---|
|frontend|production|80|
|backend|production|8080|

Create one Ingress resource to route requests based on hostnames.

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


Here:

- Requests to `frontend.local` go to the frontend Service.
- Requests to `backend.local` go to the backend Service.
- Both Services are in the same namespace as the Ingress.

### **Path matching**

Ingress supports three path types:

|Path type|Behavior|
|---|---|
|`Exact`|Matches the exact path|
|`Prefix`|Matches a path prefix, using path elements|
|`ImplementationSpecific`|Matching behavior is defined by the controller|

For example, a `Prefix` rule for `/api` can match `/api`, `/api/users`, and `/api/v1/orders`.


## **TLS termination**

You can terminate HTTPS at the Ingress Controller.

First, create a TLS Secret:

```
kubectl -n production create secret tls example-tls \
  --cert=fullchain.pem \
  --key=privkey.pem
```

Then reference it in the Ingress:

```
spec:
  ingressClassName: traefik
  tls:
    - hosts:
        - backend.local
        - frontend.local
      secretName: example-tls
```

The traffic flow becomes:

```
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

TLS termination and backend encryption are separate decisions. If you need encryption from the Ingress Controller to the application, configure HTTPS or another suitable encrypted connection on that leg as well.
