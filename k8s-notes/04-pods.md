# Section 4: Pods

> *"A Pod is the smallest deployable unit in Kubernetes."*

## What is a Pod?
- The smallest deployable unit in Kubernetes; runs **one or more containers**.
- Containers inside a Pod share the same network namespace and storage, and communicate over `localhost`.
- Usually created and managed by higher-level controllers (Deployments, ReplicaSets, etc.).

**Memory tip:** Pod = one or more containers + shared network + shared storage.

## Characteristics
- Can run one or more containers.
- Shares network (same IP address) between containers.
- Shares storage volumes between containers.
- **Ephemeral** (can be deleted and recreated).
- Usually managed by a Deployment / ReplicaSet.

```
Pod (multi-container)
├── Container 1 (app)
├── Container 2 (sidecar)
├── Shared Network (same IP)
└── Shared Storage (volumes)
```

## Types of Pods

| Single-container Pod | Multi-container Pod |
|---|---|
| Most common type | Multiple containers that work together |
| Runs only one container | Containers share network and storage |
| Used for simple applications | Used for sidecar, logging, monitoring, etc. |

## Pod Lifecycle and Phases

| Phase | Meaning |
|---|---|
| `Pending` | Pod accepted, waiting for scheduling or image download; containers not yet created |
| `Running` | Pod is running (all containers are healthy) |
| `Succeeded` | All containers have completed successfully |
| `Failed` | One or more containers have failed |
| `Unknown` | State cannot be determined (no communication with the node) |

> **Extra tip:** `Running` only means the Pod is on a node and at least one container is running or starting. It does not guarantee health; check the `READY` column. `Succeeded`, `Failed` and `Unknown` are alternative outcomes, not consecutive steps.

## Pod Restart Policies

| Policy | Description |
|---|---|
| `Always` | Always restart the container (default) |
| `OnFailure` | Restart only if the container exits with an error |
| `Never` | Do not restart the container |

## Useful Commands
```bash
kubectl get pods                    # list all pods
kubectl get pods -o wide            # with more details
kubectl describe pod <name>         # detailed information
kubectl logs <pod-name>             # view logs
kubectl delete pod <name>           # delete a pod
kubectl exec -it <pod> -- sh        # access inside container
```

> **Extra tip:** after a crash, `kubectl logs <pod> --previous` shows the logs of the container that died.

## Key Takeaway
Pods are temporary and can be deleted at any time, so use higher-level controllers like Deployments to manage them.
