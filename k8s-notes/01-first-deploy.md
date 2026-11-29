# Section 1: First Deploy

## Microservices
- Definition used in the course (Sam Newman, *Building Microservices*): **"small, autonomous services that work together"**.
- Opposite: a **monolith** — one self-contained, independent application.
- When to use them: **"when you've got a really good reason"**.

Top 3 reasons:
1. **Zero-downtime independent deployability**
2. **Isolation of data** and of the processing around that data
3. Reflecting the **organizational structure**

- A microservices app can consist of dozens of independently running services. Operating that is hard — this is where Kubernetes comes in.

## What is Kubernetes?
- **Kubernetes (K8s)**: open-source system for automating **deployment, scaling, and management** of containerized applications. Groups containers into logical units for easy management and discovery.
- You declare what you want ("6 copies of this process using X resources") and **N machines work as a single entity** to fulfill it.
- A **container orchestration system** is responsible for:
  - starting and stopping containers
  - networking between containers
  - health monitoring (restart crashed or unresponsive apps automatically)
- **Docker Compose** covers similar tasks; Kubernetes stands out with a much more robust feature set and automation.

## Cluster Basics
- **Cluster** = group of machines (**nodes**) working together.
- **Server node**: runs the **control plane** (exposes the API, maintains the cluster).
- **Agent node**: node without the control-plane role.
- Size ranges from a single node up to 5000 nodes (as of v1.36).

## Tools

| Tool | Purpose |
|---|---|
| **K3s** | Lightweight Kubernetes distribution |
| **k3d** | Runs K3s clusters inside Docker containers (no VMs or physical machines needed). Course tested with v5.8.3 |
| **kubectl** | Command-line tool for talking to the cluster |

- Permission errors with k3d → do Docker's Linux post-installation step.
- Don't run k3d with `sudo`: the kubeconfig ends up in the wrong place (not `~/.kube`).

> **Security:** the post-installation step adds your user to the `docker` group, which grants **root-level access** to the machine.

## Creating a Cluster
```bash
k3d cluster create -a 2     # 1 server node + 2 agent nodes
docker ps                   # nodes are visible as containers
```

Containers created (default cluster name `k3s-default`):

| Container | Role |
|---|---|
| `k3d-k3s-default-server-0` | Server node (control plane) |
| `k3d-k3s-default-agent-0`, `-1` | Agent nodes |
| `k3d-k3s-default-serverlb` | Load balancer proxy, forwards to port `6443` of the server node |
| `k3d-k3s-default-tools` | k3d helper container |

- The host port mapped to `6443` is chosen randomly.
- `k3d cluster create -a 2 --no-lb` skips the load balancer (port opens straight to the server node). Keep it — it enables features used later.

### Managing the Cluster
```bash
k3d cluster stop
k3d cluster start
k3d cluster delete
```

## Kubeconfig
- File describing **clusters, users, namespaces, and authentication** (certificates, passwords, API address).
- k3d creates it automatically.
- kubectl reads it from the `KUBECONFIG` environment variable, default `~/.kube/config`.

```bash
k3d kubeconfig get k3s-default                 # show contents
kubectl config use-context k3d-k3s-default     # select the cluster
kubectl cluster-info                           # verify the connection
```

> **Security:** the kubeconfig contains credentials with full access to the cluster. Never commit or share it.

## Images
- By default Kubernetes pulls images from a **registry** (Docker Hub in this course).
- Local images also work, but only with k3d:
```bash
k3d image import <image-name>
```
- Then change `imagePullPolicy` to `IfNotPresent` or `Never`:
```bash
kubectl edit deployment <deployment-name>
```
- **Default `imagePullPolicy`** depends on the tag: `Always` for `:latest` or no tag, `IfNotPresent` for any other tag.
- Windows: `kubectl edit` opens Notepad — save (`Ctrl+S`) **and close** it, otherwise changes aren't applied.

Example apps: https://github.com/kubernetes-hy/material-example

## First Deployment (Imperative)
```bash
kubectl create deployment hashgenerator-dep --image=jakousa/dwk-app1
kubectl get deployments
kubectl get pods
kubectl logs -f <pod-name>      # e.g. hashgenerator-dep-6965c5c7-2pkxc
```
- Creates a **Deployment**, which creates a **ReplicaSet**, which creates the **Pod**.

## Core Objects
- Everything that exists in Kubernetes is an **object**.

### Pod
- Abstraction around **1..N containers** that share **storage and network** — a "container of containers".
- Ephemeral: when a Pod is deleted or replaced, files inside its containers are lost.
- A crashed container inside a Deployment's Pod gets restarted automatically.

### Deployment
- Declares **which container** to run, **how** it should run, and **how many** copies.

### ReplicaSet
- Keeps the requested number of Pod replicas running (creates or deletes Pods as needed).
- **Managed by the Deployment** — don't define or edit it manually.

## Useful kubectl Features
```bash
kubectl explain pod             # description and fields of a resource
kubectl get <resource>          # list objects of a resource type
```

### Autocompletion
```bash
source <(kubectl completion bash)     # add to ~/.bashrc
source <(kubectl completion zsh)      # zsh
```
- Docker CLI → kubectl command mapping: https://kubernetes.io/docs/reference/kubectl/docker-cli-to-kubectl/

## Declarative Configuration

### Imperative vs Declarative
- **Imperative**: commands describing how things should **change**. Gets cumbersome fast:
```bash
kubectl scale deployment/hashgenerator-dep --replicas=4
kubectl set image deployment/hashgenerator-dep dwk-app1=jakousa/dwk-app1:b7fc18de2376da80ff0cfc72cf581a9f94d10e64
```
- **Declarative**: files describing how things should **be**. Sustainable and recommended.

### manifests/deployment.yaml
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hashgenerator-dep
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hashgenerator
  template:
    metadata:
      labels:
        app: hashgenerator
    spec:
      containers:
        - name: hashgenerator
          image: jakousa/dwk-app1:b7fc18de2376da80ff0cfc72cf581a9f94d10e64
```

| Field | Meaning |
|---|---|
| `kind` | Type of object |
| `metadata.name` | Name of the object |
| `spec.replicas` | Number of Pods |
| `spec.selector` / `template.metadata.labels` | Labels linking the Deployment to its Pods (covered later) |
| `containers` | Container name and image |

### Apply and Delete
```bash
kubectl delete deployment hashgenerator-dep        # remove the imperative one
kubectl apply -f manifests/deployment.yaml
kubectl delete -f manifests/deployment.yaml

# manifests can be applied straight from a URL
kubectl apply -f https://raw.githubusercontent.com/kubernetes-hy/material-example/master/app1/manifests/deployment.yaml
```

> **Security:** read a remote manifest before applying it — it runs whatever it declares in your cluster.

## Updating an Application
- Applying a modified manifest on top of the existing object triggers a **rolling update** (minimal or no downtime).
- **Anti-patterns:**
  - `delete` as a way to update — last resort only
  - imperative changes — the files no longer describe the real state (lowers the **bus factor**)
- An update only happens if the manifest **changes**, so use a **new image tag** for every new version.

### Basic Workflow
```bash
docker build -t <image>:<new_tag> .
docker push <image>:<new_tag>
# update the tag in deployment.yaml, then:
kubectl apply -f manifests/deployment.yaml
```
- A more elegant way is covered in Chapter 4.

## Editor Tip
- VS Code + Microsoft's **Kubernetes** extension: autofill, definitions, syntax checks (and warnings such as missing resource limits).

## Key Takeaways
| Concept | Summary |
|---|---|
| Kubernetes | Orchestrator: starts/stops containers, networking, health monitoring |
| Cluster | Server nodes (control plane) + agent nodes |
| k3d | K3s cluster running in Docker containers |
| kubectl | CLI to the cluster, configured via kubeconfig |
| Pod | 1..N containers sharing storage and network |
| ReplicaSet | Keeps the desired number of Pods running |
| Deployment | Manages ReplicaSets and rolling updates |
| Declarative | `kubectl apply -f` with YAML manifests, new tag per version |
