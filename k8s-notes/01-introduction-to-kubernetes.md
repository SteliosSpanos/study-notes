# Section 1: Introduction to Kubernetes

> *"Kubernetes turns complex infrastructure into simple operations."*

## What is Kubernetes?
- **Kubernetes (K8s)**: open-source **container orchestration platform** that automates the deployment, scaling, management and operation of containerized applications.

**Memory tip:** Kubernetes = Container Orchestration Platform.

## Why Kubernetes?
- Running containers manually is difficult at scale.
- Kubernetes automates container management.
- Helps you focus on building applications instead of managing infrastructure.

## Containers vs Kubernetes

| Containers (e.g. Docker) | Kubernetes |
|---|---|
| Runs a single container | Manages multiple containers |
| Manual deployment and scaling | Automatic deployment and scaling |
| No self-healing | Self-healing (restarts failed containers) |
| Works on a single machine | Works across multiple machines (cluster) |
| You manage everything | Automates orchestration, networking, storage, etc. |

## Key Features
- Automatic deployment and scaling
- Self-healing (restarts failed containers)
- Load balancing and service discovery
- Rolling updates and rollbacks
- Storage orchestration
- Secret and configuration management
- Works on multiple cloud providers
- Open source and large community support

## How Kubernetes Works (High Level)
```
Developer → Container (Docker image) → Kubernetes → Pods → Services → Users (application)
```

## Applications of Kubernetes
- Web applications
- Microservices architecture
- AI / Machine Learning workloads
- Big data processing
- CI/CD pipelines
- Enterprise applications
- Multi-cloud and hybrid cloud environments
- Development and testing environments
- Edge computing

> **k3d:** runs a lightweight Kubernetes (K3s) cluster inside Docker containers, ideal for practising these notes locally.
> ```bash
> k3d cluster create demo -a 2     # 1 server + 2 agent nodes
> kubectl get nodes
> k3d cluster delete demo
> ```
> All k3d commands: [Section 16: k3d Reference](16-k3d-reference.md).
