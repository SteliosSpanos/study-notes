# Section 2: Kubernetes Architecture

> *"Control Plane manages, Worker Nodes run."*

## What is Kubernetes Architecture?
- Kubernetes follows a **master-worker architecture**.
- A cluster consists of a **Control Plane** (master) and **Worker Nodes**.
- The control plane manages the cluster; worker nodes run the applications (containers).

**Memory tip:** Control Plane = Brain, Worker Node = Muscles.

```
Kubernetes Cluster
├── Control Plane (Master Node)
│   ├── kube-apiserver
│   ├── etcd                      (stores cluster data)
│   ├── kube-scheduler            (assigns pods to nodes)
│   └── kube-controller-manager   (manages cluster state)
└── Worker Node(s)
    ├── kubelet                   (manages pods)
    ├── kube-proxy                (handles networking)
    ├── Container Runtime         (e.g. containerd / Docker)
    └── Pods
```

## Components in Detail

| Component | Runs On | Description |
|---|---|---|
| `kube-apiserver` | Control Plane | Front-end for the control plane. Exposes REST APIs |
| `etcd` | Control Plane | Distributed key-value store holding all cluster data |
| `kube-scheduler` | Control Plane | Decides which node to place a new pod on |
| `kube-controller-manager` | Control Plane | Runs controllers (e.g. deployment, node, replica set) |
| `kubelet` | Worker Node | Makes sure containers in a pod are running |
| `kube-proxy` | Worker Node | Handles networking and service discovery |
| Container Runtime | Worker Node | Runs containers (e.g. containerd, Docker, CRI-O) |

## Flow Example: Deploying a Pod
1. You apply a YAML file using `kubectl`.
2. The request goes to `kube-apiserver`.
3. The scheduler selects a worker node.
4. `kubelet` pulls the container image using the container runtime.
5. The Pod is created and runs on the worker node.

## Important
- The control plane can run on a single node (for learning), but in production it is **highly available** (multiple nodes).
- Worker nodes can be added or removed as needed (scaling).
- Kubernetes continuously works to maintain the **desired state**.

> **Extra tip:** built-in Docker Engine support (dockershim) was removed in Kubernetes 1.24. Images built with Docker still run, since containerd and CRI-O use the same image format.

> **k3d:** control plane = **server** nodes, worker nodes = **agent** nodes. `docker ps` shows each node as a container. K3s uses SQLite instead of etcd by default for a single server.
