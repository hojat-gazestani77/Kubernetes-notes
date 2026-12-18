## **What happens behind the scenes?**

When you create a Service, Kubernetes needs to know which Pods are its endpoints.

```bash
selector:
  app: backend
```

The control plane identifies matching Pods and maintains EndpointSlices.


inspect them:

```bash
kubectl get svc
kubectl get endpoints
kubectl get endpointslices
```


Example:

```bash
kubectl describe svc backend

kubectl get endpointslices \
  -l kubernetes.io/service-name=backend
```


An EndpointSlice contains information about the available endpoints, including their IP addresses and ports.

The Service controller and EndpointSlice controller maintain this information as Pods are created, deleted or change readiness.

**Important:** A Service is not normally a physical process listening on its ClusterIP. It is an abstraction implemented through the cluster networking data plane.