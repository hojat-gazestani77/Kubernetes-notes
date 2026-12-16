
Maps a Kubernetes Service name to an external DNS name.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: database.example.com
```

Now an application can use:

```
nslookup external-db.default.svc.cluster.local
```

The DNS response points to `database.example.com`.

