# Section 9: Namespaces and Resource Management

> *"Namespaces separate resources, resource limits keep your cluster healthy."*

## What is a Namespace?
- A **logical isolation unit** within a cluster.
- Divides cluster resources among teams, projects or environments (dev, staging, prod).
- Resources in one namespace are isolated from others.
- Kubernetes has a namespace called `default`.

**Memory tip:** Namespace = separate environments in the same cluster (like folders on a computer).

> **Extra tip:** namespaces do **not** block network traffic between each other. That needs NetworkPolicies.

## Why Use Namespaces?
- Isolate environments (dev / staging / prod)
- Organize resources by team or project
- Apply resource quotas and policies per namespace
- Avoid naming conflicts
- Improve security and access control

```
Kubernetes Cluster
├── dev namespace       (Pods, Services, Deployments)
├── staging namespace   (Pods, Services, Deployments)
└── prod namespace      (Pods, Services, Deployments)
```

## Common Namespaces

| Namespace | Purpose |
|---|---|
| `default` | Default namespace for resources |
| `kube-system` | System components (created by Kubernetes) |
| `kube-public` | Public resources (readable by all) |
| `kube-node-lease` | Node heartbeats and leases |
| custom (e.g. `dev`) | User created for a specific environment |

## Useful Commands
```bash
kubectl get namespaces                # list all namespaces
kubectl create namespace <name>       # create namespace
kubectl get pods -n <name>            # get pods in namespace
kubectl get all -n <name>             # all resources in namespace
kubectl delete namespace <name>       # delete namespace
```

> **Extra tip:** deleting a namespace deletes everything inside it. To change your default namespace:
> `kubectl config set-context --current --namespace=<name>`

## Resource Management
- Ensures fair usage of cluster resources like CPU and memory.
- Prevents a single team or app from consuming all resources.
- Mainly done with **ResourceQuota** and **LimitRange**.

### ResourceQuota
- Limits the **total** resources (CPU, memory, Pods, etc.) usable in a namespace.
- Helps prevent resource exhaustion.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    pods: "10"
    requests.cpu: "4"
    requests.memory: "8Gi"
```

### LimitRange
- Sets default and maximum/minimum limits for **individual** Pods or containers in a namespace.
- Ensures Pods request and limit reasonable resources.

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: dev-limits
  namespace: dev
spec:
  limits:
    - type: Container
      default:
        cpu: "500m"
        memory: "512Mi"
      defaultRequest:
        cpu: "250m"
        memory: "256Mi"
```

> **Extra tip:** the course image splits `default` and `defaultRequest` into two list items and omits `type`. It is corrected above, because `type` is required.

## Common Resource Types

| Resource | Description |
|---|---|
| `cpu` | Amount of CPU (e.g. `500m`, `1`) |
| `memory` | Memory (e.g. `512Mi`, `1Gi`) |
| `pods` | Maximum number of Pods |
| `services` | Maximum number of Services |
| `persistentvolumeclaims` | Maximum number of PVCs |
| `configmaps` | Maximum number of ConfigMaps |
| `secrets` | Maximum number of Secrets |

## Key Takeaway
Use Namespaces to organize, ResourceQuotas to control usage, and limits to keep the cluster stable.
