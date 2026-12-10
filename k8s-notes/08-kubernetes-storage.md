# Section 8: Kubernetes Storage

> *"Storage gives persistence to your applications."*

## Why Storage in Kubernetes?
- Containers are ephemeral (data is lost when the Pod is deleted).
- **Persistent storage** retains application data even if Pods restart or get rescheduled.
- Kubernetes provides a flexible system using **Volumes, PersistentVolumes and PersistentVolumeClaims**.

**Memory tip:** Pod = Temporary, PVC = Request, PV = Actual Storage, StorageClass = Defines type.

## Key Components

| Component | Description | Analogy |
|---|---|---|
| Volume | Storage attached to a Pod | A folder inside a Pod |
| PersistentVolume (PV) | Actual storage in the cluster (from an admin or dynamically) | A physical disk |
| PersistentVolumeClaim (PVC) | Request for storage by a user | A request form |
| StorageClass | Defines type of storage (SSD, HDD, etc.) | A template |
| Dynamic Provisioning | Automatically creates a PV when a PVC is created | Auto-approval system |

## How it Works
```
Pod (uses PVC) → PVC (requests storage) → PV (provides storage)
→ StorageClass (defines type) → Actual storage (cloud / on-prem)
```

A PV can be created manually, or dynamically (using a StorageClass) when a PVC is created.

## Types of Volumes

| Type | Description |
|---|---|
| `emptyDir` | Temporary storage (deleted when the Pod is removed) |
| `hostPath` | Mounts a directory from the node |
| `persistentVolumeClaim` | Uses a PVC for persistent storage |
| `nfs` | Network file system storage |
| `configMap` / `secret` | Mounts config or secret as a volume |
| Cloud provider volumes | EBS (AWS), PD (GCP), Disk (Azure), etc. |

## Example: PersistentVolumeClaim
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc                 # PVC name
spec:
  accessModes:                 # access mode
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi             # request 5 GB storage
  storageClassName: standard   # use default storage class
```

> **k3d:** the default StorageClass is **`local-path`**, not `standard`, so this PVC stays `Pending`. Use `storageClassName: local-path` or remove the line. A `local-path` PVC also stays `Pending` until a Pod uses it, and its data lives on one node.

## Useful Commands
```bash
kubectl get pv                    # list persistent volumes
kubectl get pvc                   # list persistent volume claims
kubectl describe pvc <name>       # details of PVC
kubectl describe pv <name>        # details of PV
kubectl get storageclass          # list storage classes
```

## Key Takeaway
Use PersistentVolumes and PersistentVolumeClaims to keep application data safe and persistent even if Pods are recreated.
