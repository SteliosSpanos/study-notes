# Section 14: Storage, Configuration and Observability

> *"Monitor today, for a healthier cluster tomorrow."*

## Persistent Storage
- Containers are ephemeral; data is lost if a Pod restarts.
- **PersistentVolumes (PV)** provide storage in the cluster, independent of the Pod lifecycle.
- **PersistentVolumeClaims (PVC)** are requests for storage by users.
- Supports various storage types (EBS, NFS, Ceph, etc.).
- **Access modes**: `ReadWriteOnce` (RWO), `ReadOnlyMany` (ROX), `ReadWriteMany` (RWX).

**Memory tip:** PV = Actual Storage, PVC = Request for Storage, Pod = Uses PVC.

```
Pod → PersistentVolumeClaim → PersistentVolume → Storage (EBS / NFS / etc.)
```

## PV vs PVC

| Feature | PersistentVolume | PersistentVolumeClaim |
|---|---|---|
| Purpose | Actual storage in cluster | Request for storage by user |
| Created by | Admin or dynamically | User (via YAML) |
| Lifecycle | Independent of Pod | Bound to a PV |
| Access modes | RWO, ROX, RWX | Specifies required access mode |
| Example | AWS EBS, NFS, Ceph | Requests 10Gi, RWO |

## Example: PVC and PV
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  hostPath:
    path: /data
```

> **k3d:** with a default StorageClass, this PVC gets a new `local-path` volume instead of binding to `my-pv`. Add `storageClassName: ""` to the PVC to bind the manual PV. `hostPath` points inside the node container, not at your machine.

## Key Storage Takeaways
- Use PVCs to request storage and PVs to provide it.
- Storage makes applications stateful and durable.
- Choose the StorageClass that fits your environment (e.g. EBS for AWS).

## Monitoring, Logging and Troubleshooting
- Monitoring keeps the cluster healthy and identifies issues early.
- Logging helps debug applications.
- Common tools: Prometheus + Grafana (monitoring), EFK/ELK (logging), `kubectl` (troubleshooting).
- Check resource usage, Pod status, events and logs when debugging.

## Useful Commands
```bash
kubectl get nodes                # check node status
kubectl get pods -A              # all pods in all namespaces
kubectl logs <pod>               # view logs
kubectl describe pod <pod>       # detailed info
kubectl top pod                  # resource usage (needs metrics-server)
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl get pv,pvc               # view storage
kubectl get svc                  # check services
```

> **k3d:** K3s includes metrics-server, so `kubectl top` works without installing anything.

## Monitoring Tools

| Tool | Purpose |
|---|---|
| Prometheus | Collects and stores metrics |
| Grafana | Visualizes metrics (dashboards) |
| ELK / EFK | Centralized logging (Elasticsearch, Fluentd, Kibana) |
| kube-state-metrics | Exposes Kubernetes object metrics |
| metrics-server | Provides resource usage (CPU / memory) |

## Common Issues and Fixes

| Issue | Fix |
|---|---|
| Pod `Pending` | Check events, resource limits, node capacity |
| `ImagePullError` | Check image name, registry access, secrets |
| `CrashLoopBackOff` | Check logs and application configuration |
| Service not reachable | Check service type, endpoints, network policy |
| PVC not bound | Check storage class, access modes, available PVs |

> **k3d:** `ImagePullError` on a locally built image usually means it wasn't imported: `k3d image import <image> -c <cluster-name>`.
