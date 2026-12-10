# Section 3: Kubernetes Objects

> *"Everything in Kubernetes is an Object."*

## What are Kubernetes Objects?
- **Persistent entities** in the cluster used to define the **desired state** of your application.
- Defined using **YAML** (or JSON) files.
- Kubernetes continuously works to match the actual state with the desired state.

**Memory tip:** you don't tell Kubernetes *how* to do things, you tell it *what* you want. Kubernetes handles the *how*.

## Common Kubernetes Objects

| Object | Purpose | Example |
|---|---|---|
| Pod | Smallest deployable unit, runs containers | `nginx-pod` |
| Deployment | Manages and updates Pods | `web-app` |
| ReplicaSet | Maintains desired number of Pods | `web-app-rs` |
| Service | Exposes Pods and provides networking | `nginx-svc` |
| Namespace | Logical isolation of resources | `dev`, `prod` |
| ConfigMap | Stores non-sensitive configuration data | `app-config` |
| Secret | Stores sensitive data (encrypted) | `db-credentials` |
| Job | Runs a one-time task | `data-migration` |
| CronJob | Runs periodic tasks (like cron) | `backup-job` |
| PersistentVolume (PV) | Provides storage in the cluster | `pv-data` |
| PersistentVolumeClaim (PVC) | Request for storage | `pvc-data` |
| Ingress | Manages external HTTP/HTTPS access | `web-ingress` |

> **Extra tip:** Secrets are only **base64 encoded** by default, not encrypted. Encryption at rest has to be enabled separately.

## Relationship Between Objects
```
Deployment → ReplicaSet → Pod → Service → Ingress
(updates and   (maintains    (runs        (network     (exposes to
 scaling)       replicas)     containers)  access)      internet)
```

## Example: Simple Nginx Deployment
`nginx-deployment.yaml`
```yaml
apiVersion: apps/v1          # API version
kind: Deployment             # type of object
metadata:
  name: nginx                # name of deployment
spec:
  replicas: 3                # desired number of pods
  selector:
    matchLabels:             # label to identify pods
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:            # container details
        - name: nginx        # container name
          image: nginx:latest   # container image
```

> **Extra tip:** apply and manage YAML files with:
> ```bash
> kubectl apply -f nginx-deployment.yaml     # create or update from a file
> kubectl apply -f manifests/                # every manifest in a folder
> kubectl apply -f <url>                     # from a URL (read it first)
> kubectl diff -f nginx-deployment.yaml      # preview changes
> kubectl get -f nginx-deployment.yaml       # check what the file created
> kubectl delete -f nginx-deployment.yaml    # remove what the file defines
> ```

## Useful Commands
```bash
kubectl get all                  # view all resources
kubectl get pods                 # list pods
kubectl get deployments          # list deployments
kubectl get svc                  # list services
kubectl get ns                   # list namespaces
kubectl describe <object>        # detailed info
kubectl delete <object>          # delete resource
```

> **Extra tip:** `kubectl get all` does not show everything: ConfigMaps, Secrets, Ingresses and PVCs are left out. `kubectl explain <resource>` documents any object's fields.

## Key Takeaway
Kubernetes uses objects to manage your application's desired state. You define the state, Kubernetes makes it happen.
