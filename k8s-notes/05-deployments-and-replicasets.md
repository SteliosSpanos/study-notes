# Section 5: Deployments and ReplicaSets

> *"Deployment manages change, ReplicaSet maintains stability."*

## What is a Deployment?
- A higher-level controller that manages **ReplicaSets** and provides declarative updates for applications.
- Lets you deploy, scale and update your application **without downtime**.
- You define the desired state (number of replicas, container image); Kubernetes takes care of the rest.

## What is a ReplicaSet?
- Ensures a specified number of Pod replicas are always running.
- Creates or removes Pods to match the desired count.
- Usually managed by a Deployment (you rarely create it directly).

**Memory tip:** Deployment = Plan and Update, ReplicaSet = Maintain Replica Count.

```
Deployment (desired state) → ReplicaSet (maintains pods) → Pods (running containers)
```

## Key Differences

| Feature | Deployment | ReplicaSet |
|---|---|---|
| Purpose | Manages application (updates, scaling) | Maintains desired number of Pods |
| Level | Higher-level controller | Lower-level controller |
| Creates/Manages | ReplicaSets | Pods |
| Usage | Used by developers (common) | Usually managed by Deployment |
| Updates | Rolling updates and rollbacks | No built-in update mechanism |
| Configuration | `deployment.yaml` | `replicaset.yaml` |

## Deployment Workflow
```
Update (app v2) → Deployment creates new ReplicaSet → New ReplicaSet creates new Pods
→ Old ReplicaSet terminates old Pods → Application updated
```

## Rolling Update Strategy
- Gradually replaces old Pods with new ones.
- Ensures zero downtime.
- Update behavior is controlled with:
  - `maxSurge`: extra Pods allowed during the update
  - `maxUnavailable`: Pods that can be unavailable

> **Extra tip:** zero downtime in practice also needs a **readiness probe**, otherwise traffic can reach Pods that are not ready yet.

## Rollback
- If the new version has issues, you can roll back to the previous version.
- Kubernetes keeps a history of previous ReplicaSets.

## Quick Example
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
        - name: nginx
          image: nginx:latest
```

## Useful Commands
```bash
kubectl create deployment <name> --image=<image>   # create deployment
kubectl get deployments                            # list deployments
kubectl describe deployment <name>                 # details
kubectl scale deployment <name> --replicas=5       # scale
kubectl rollout status deployment <name>           # check rollout status
kubectl rollout undo deployment <name>             # rollback to previous version
kubectl rollout history deployment <name>          # deployment history
```

> **k3d:** to use a locally built image, import it into the cluster and use a specific tag (not `latest`):
> ```bash
> k3d image import my-app:v1 -c <cluster-name>
> ```

## Key Takeaway
Use Deployments to manage your application. Kubernetes handles the ReplicaSets and Pods for you.
