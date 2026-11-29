# Section 3: Introduction to Networking

## Example App
- An HTTP server answering with two hashes: one stored for the lifetime of the process, one generated per request (`Application abc123. Request 94k9m2`).
- Listens on port **3000** by default.
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes-hy/material-example/master/app2/manifests/deployment.yaml
```

> **Security:** read a remote manifest before applying it.

- Environment variables for containers: https://kubernetes.io/docs/tasks/inject-data-application/define-environment-variable-container/

## Port Forwarding
```bash
kubectl get po
kubectl port-forward <pod-name> 3003:3000     # local port 3003 → Pod port 3000
```
- Opens `http://localhost:3003`, bound to localhost only.
- For **debugging and development**, not production.

## Ways to Expose an App
- Docker only needs `-p 3003:3000`. Kubernetes uses resources instead:
  - **Service**
  - **Ingress**
  - **Gateway API** (newest, Chapter 4)

## Preparing the k3d Cluster
- The cluster runs inside Docker containers, so ports must be published from the host into the cluster first.
- By default only the Kubernetes API is reachable: a random host port → load balancer → `6443` on the server node.

```bash
k3d cluster delete     # removes the cluster and everything in it
k3d cluster create --port 8082:30080@agent:0 -p 8081:80@loadbalancer --agents 2
```

| Mapping | Traffic path |
|---|---|
| `8081:80@loadbalancer` | host `8081` → load balancer → port `80` on **all nodes** |
| `8082:30080@agent:0` | host `8082` → load balancer → port `30080` on **agent-0** |

- `-p` and `--port` are the same flag.
- A node filter such as `@agent:0` is **proxied through the load balancer** by default. Add `:direct` (`@agent:0:direct`) to publish on the node container itself.
- The number of host ports opened at creation is limited, but enough for the course.

> **Security:** published ports listen on **all host interfaces**. Prefix with `127.0.0.1:` (`-p 127.0.0.1:8081:80@loadbalancer`) to keep them local.

## Services
- Pods are **ephemeral**, so communication must not depend on any specific Pod.
- A **Service** gives a stable way to reach the app (from inside or outside the cluster) and **routes and load balances** to the matching Pods.

### Service Types

| Type | Reachable from | Notes |
|---|---|---|
| `ClusterIP` | Inside the cluster | Internal IP; the default type |
| `NodePort` | Outside, on a port of **every node** | Port 30000–32767, one per app; not used in production |
| `LoadBalancer` | Outside, through an external load balancer | Needs a provider (typically cloud, may cost money); Chapter 4 |

- A `LoadBalancer` Service is not the same thing as the k3d load balancer container.

### NodePort Example
`manifests/service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: hashresponse-svc
spec:
  type: NodePort
  selector:
    app: hashresponse      # Pod label declared in the Deployment
  ports:
    - name: http
      nodePort: 30080      # opened on every node (30000-32767)
      protocol: TCP
      port: 1234           # Service port inside the cluster
      targetPort: 3000     # port the container listens on
```
```bash
kubectl apply -f manifests/service.yaml
```

| Port field | Used by |
|---|---|
| `nodePort` | Clients outside the cluster (`<node>:30080`) |
| `port` | Clients inside the cluster (`hashresponse-svc:1234`) |
| `targetPort` | The container receiving the traffic |

Traffic from the host:
```
localhost:8082
  → k3d load balancer
  → agent-0:30080        (NodePort)
  → Pod:3000             (on any node)
```
- `@agent:0` only decides **which node receives the traffic from the host**. Service networking then routes to the right Pod, wherever it runs.

## Ingress
- **Ingress** = incoming network access, working at **layer 7** (HTTP). Services work at **layer 4** (TCP/UDP).
- Similar to a **reverse proxy** such as Nginx (see Nginx notes, Section 5).
- Typical production setup: a LoadBalancer first, then Ingress for routing.
- Needs an **Ingress controller** to work. K3s ships with **Traefik**; others include Istio and NGINX-based controllers.

### Switching to Ingress
Remove the NodePort Service:
```bash
kubectl delete -f manifests/service.yaml
```

`manifests/service.yaml` as **ClusterIP**:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: hashresponse-svc
spec:
  type: ClusterIP
  selector:
    app: hashresponse
  ports:
    - port: 2345
      protocol: TCP
      targetPort: 3000
```

`manifests/ingress.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: dwk-material-ingress
spec:
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: hashresponse-svc
                port:
                  number: 2345      # must match the Service "port"
```
```bash
kubectl apply -f manifests       # applies every manifest in the folder
kubectl get svc,ing
```

Traffic from the host (`http://localhost:8081`):
```
localhost:8081
  → k3d load balancer
  → node:80
  → Ingress controller (Traefik)
  → Ingress rule: /  → hashresponse-svc:2345
  → Service: 2345 → targetPort 3000
  → Pod:3000
```

### Multiple Apps on One Ingress
- Add more entries under `paths` to route by path (e.g. `/pingpong` to another Service).
- The path reaches the app **unchanged**, so the app must handle `/pingpong` itself (or the Ingress controller must be configured to rewrite it).
- Two Ingresses claiming the same path (e.g. `/`) interfere with each other.
- Docs: https://kubernetes.io/docs/concepts/services-networking/ingress/#the-ingress-resource

## Key Takeaways
| Concept | Summary |
|---|---|
| `port-forward` | Local port to a Pod, for debugging only |
| k3d ports | Published at cluster creation, proxied by the load balancer |
| Service | Stable, load-balanced access to Pods chosen by labels |
| ClusterIP | Internal access only |
| NodePort | Port 30000–32767 on every node |
| LoadBalancer | External load balancer, usually from a cloud provider |
| Ingress | HTTP routing to Services, needs a controller (Traefik in K3s) |
| Gateway API | Newer alternative, Chapter 4 |
