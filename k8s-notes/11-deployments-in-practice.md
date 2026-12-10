# Section 11: Deployments and ReplicaSets in Practice

> *"Deployments help you run and update applications reliably."*

## What is a Deployment?
- A higher-level controller that manages ReplicaSets and provides declarative updates.
- Ensures the desired number of Pods are always running.
- Helps with rolling updates, rollbacks and self-healing.
- Commonly used to run **stateless** applications.

## What is a ReplicaSet?
- Ensures a specified number of identical Pods are always running.
- Mostly managed by a Deployment (you usually don't create it directly).
- If a Pod fails, the ReplicaSet creates a new one automatically.

**Memory tip:** Deployment = Manage and Update, ReplicaSet = Maintain Replicas, Pod = Actual Running Instance.

```
Deployment (desired state)
        ↓
ReplicaSet (maintains replicas)
   ↓      ↓      ↓
  Pod    Pod    Pod
```

## Key Differences

| Feature | Deployment | ReplicaSet |
|---|---|---|
| Purpose | Manage application lifecycle (updates, rollbacks) | Maintain desired number of Pods |
| Created by | User (`kubectl` or manifest) | Deployment |
| Updates | Rolling updates and rollback | No update mechanism |
| Usage | Recommended (high-level) | Usually not created directly |
| Self-healing | Yes | Yes |

## Example: Deployment YAML
```yaml
apiVersion: apps/v1          # API version for Deployment
kind: Deployment             # type of resource
metadata:
  name: nginx-deployment
spec:
  replicas: 3                # desired number of Pods
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
```

## Common Deployment Commands
```bash
kubectl create deployment <name> --image=<image>
kubectl get deployments
kubectl describe deployment <name>
kubectl edit deployment <name>
kubectl scale deployment <name> --replicas=5
kubectl rollout status deployment <name>
kubectl rollout history deployment <name>
kubectl rollout undo deployment <name>
kubectl delete deployment <name>
```

> **Extra tip:** `kubectl create deployment <name> --image=<image> --dry-run=client -o yaml` generates a starting manifest. Changes made with `kubectl edit` or `scale` are not saved to your YAML files.

## Key Takeaway
- Use Deployments to manage your applications.
- They provide rolling updates, rollback and self-healing.
- ReplicaSets ensure the desired number of Pods are running.
- You usually don't need to create ReplicaSets manually.
