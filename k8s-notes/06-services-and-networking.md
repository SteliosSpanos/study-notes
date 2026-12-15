# Section 6: Services and Networking

> *"Services give stable network access to Pods."*

## What is a Service?
- An abstraction that defines a **logical set of Pods** and a **stable network endpoint** to access them.
- Pods are ephemeral, so a Service provides a stable IP/DNS name to reach them.
- Uses **labels and selectors** to route traffic to the correct Pods.

**Memory tip:** Pod IP = Temporary, Service IP = Stable.

## Why Services?
- Pods can be created, deleted or replaced at any time.
- A Service provides a consistent way to access your application.
- Enables load balancing across multiple Pods.
- Supports different access types (internal or external).

```
Client (browser / app) ↔ Service (load balancer) ↔ Pods (nginx, nginx, nginx)
```

## Types of Services

| Type | Purpose | Accessible From | Use Case |
|---|---|---|---|
| `ClusterIP` | Default, exposes service inside the cluster | Only within cluster | Internal communication (e.g. backend) |
| `NodePort` | Static port on each node | Outside, via `<NodeIP>:<Port>` | Development / testing |
| `LoadBalancer` | External load balancer (cloud provider) | Outside, via cloud LB | Production (AWS ELB, GCP LB, Azure LB) |
| `ExternalName` | Maps to an external DNS name | Outside (external service) | External database or API |

## Service Type Examples

### 1. ClusterIP (default)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 8080
```

### 2. NodePort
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
      nodePort: 30007
```

### 3. LoadBalancer
```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  type: LoadBalancer
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 8080
```

### 4. ExternalName
```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  type: ExternalName
  externalName: mysql.example.com
```

## Useful Commands
```bash
kubectl get services                  # list services
kubectl get svc                       # short form
kubectl describe svc <name>           # details
kubectl delete svc <name>             # delete service
kubectl get endpoints                 # see backend pods
kubectl get pods -l app=backend       # pods with label
```

> **Extra tip:** the Endpoints API is deprecated since Kubernetes 1.33; `kubectl get endpointslices` is the replacement. An empty list usually means the selector doesn't match any Pod labels.

> **Extra tip:** a **headless Service** sets `clusterIP: None`. It gets no virtual IP and no load balancing; DNS returns the IPs of the individual Pods instead. Used with StatefulSets so each Pod gets a stable DNS name such as `db-0.db-headless.default.svc.cluster.local`.
> ```yaml
> apiVersion: v1
> kind: Service
> metadata:
>   name: db-headless
> spec:
>   clusterIP: None
>   selector:
>     app: db
>   ports:
>     - port: 5432
> ```

> **k3d:** node ports aren't reachable from your machine unless mapped when the cluster is created:
> ```bash
> k3d cluster create -a 2 \
>   -p "30007:30007@agent:0" \
>   -p "8081:80@loadbalancer"
> ```
> `LoadBalancer` Services work without a cloud provider thanks to K3s's built-in ServiceLB.

## Key Takeaway
Services decouple your application from the underlying Pods and provide a stable way to access them.
