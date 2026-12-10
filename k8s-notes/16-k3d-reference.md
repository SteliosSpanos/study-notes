# Section 16: k3d Reference

> Extra material, not from the course images. Commands checked against `k3d` v5.9.0 help output (default K3s `v1.35.5-k3s1`).

## What is k3d?
- **K3s**: lightweight Kubernetes distribution, installed on a real machine or VM.
- **k3d**: wrapper CLI that runs K3s inside **Docker containers**. Every node is a container on a shared Docker network.
- `kubectl` works the same on both; the difference is cluster lifecycle.

| Container | Role |
|---|---|
| `k3d-<cluster>-server-0` | Server node (control plane) |
| `k3d-<cluster>-agent-0` | Agent (worker) node |
| `k3d-<cluster>-serverlb` | Load balancer in front of the cluster (API and mapped ports) |
| `k3d-<cluster>-tools` | Helper container (e.g. image import) |

- The default cluster name is `k3s-default`.
- Don't run `k3d` with `sudo`: the kubeconfig ends up in the wrong place.

> **Security:** running Docker without `sudo` means being in the `docker` group, which grants **root-level access** to the machine.

## k3d vs K3s on the Command Line

| Task | K3s | k3d |
|---|---|---|
| Create | `curl -sfL https://get.k3s.io \| sh -` | `k3d cluster create demo` |
| Add nodes | installer with `K3S_URL` and `K3S_TOKEN` | `-a 2` or `k3d node create` |
| Stop / start | `sudo systemctl stop k3s` / `start k3s` | `k3d cluster stop demo` / `start demo` |
| Delete | `sudo /usr/local/bin/k3s-uninstall.sh` | `k3d cluster delete demo` |
| kubectl | `sudo k3s kubectl get nodes` | `kubectl get nodes` |
| Kubeconfig | `/etc/rancher/k3s/k3s.yaml` | merged into `~/.kube/config` |
| Server flags | `k3s server --disable traefik` | `--k3s-arg "--disable=traefik@server:*"` |
| Load local image | `sudo k3s ctr images import app.tar` | `k3d image import app:v1 -c demo` |
| Server logs | `sudo journalctl -u k3s` | `docker logs k3d-demo-server-0` |

## Cluster Commands
```bash
k3d cluster create demo                  # 1 server node
k3d cluster create demo -s 3 -a 2        # 3 servers + 2 agents
k3d cluster list                         # list clusters
k3d cluster stop demo                    # stop, keeps state
k3d cluster start demo
k3d cluster restart demo
k3d cluster delete demo
k3d cluster delete --all                 # deletes EVERY cluster
```

### Create Flags

| Flag | Meaning |
|---|---|
| `-s`, `--servers` | Number of server nodes |
| `-a`, `--agents` | Number of agent nodes |
| `-p`, `--port` | Map a port: `HOSTPORT:CONTAINERPORT@NODEFILTER` |
| `--api-port` | Host port for the Kubernetes API |
| `-i`, `--image` | K3s image, to pick the Kubernetes version |
| `-v`, `--volume` | Mount a host directory into nodes |
| `-e`, `--env` | Environment variable on nodes |
| `--k3s-arg` | Pass a flag to K3s |
| `--k3s-node-label` | Label Kubernetes nodes |
| `--servers-memory`, `--agents-memory` | Memory limits |
| `--registry-create`, `--registry-use` | Create or attach a local registry |
| `--no-lb` | No load balancer container |
| `--network` | Join an existing Docker network |
| `-c`, `--config` | Create from a config file |

```bash
k3d cluster create demo --image rancher/k3s:v1.35.5-k3s1
k3d cluster create demo -v /tmp/kube:/data@all
k3d cluster create demo --k3s-arg "--disable=traefik@server:*"
```

**Node filters** choose which nodes a flag applies to: `@server:0`, `@agent:0,1`, `@server:*`, `@all`, `@loadbalancer`.

## Exposing Ports
```bash
# at creation
k3d cluster create demo -a 2 \
  -p "8081:80@loadbalancer" \
  -p "30007:30007@agent:0"

# on an existing cluster (experimental)
k3d cluster edit demo --port-add "8082:80@loadbalancer"
```

- `8081:80@loadbalancer` reaches Ingress (Traefik) and `LoadBalancer` Services.
- `30007:30007@agent:0` reaches a `NodePort` Service.

> **Security:** without a host address, mapped ports listen on all interfaces. Use `127.0.0.1:8081:80@loadbalancer` to keep them local.

## Node Commands
```bash
k3d node list
k3d node create extra --cluster demo               # add an agent
k3d node create extra --cluster demo --replicas 2
k3d node stop k3d-demo-agent-0                     # simulate a node failure
k3d node start k3d-demo-agent-0
k3d node delete k3d-extra-0
```

## Images
```bash
docker build -t my-app:v1 .
k3d image import my-app:v1 -c demo           # from local Docker
k3d image import app.tar -c demo             # from a tar archive
```
- Without `-c` the target is `k3s-default`.
- Use a specific tag, or set `imagePullPolicy: IfNotPresent`. With `:latest` Kubernetes tries to pull from a registry.

## Local Registry
```bash
k3d registry create myregistry.localhost --port 5000
k3d cluster create demo --registry-use k3d-myregistry.localhost:5000

docker tag my-app:v1 localhost:5000/my-app:v1
docker push localhost:5000/my-app:v1

k3d registry list
k3d registry delete k3d-myregistry.localhost
```
- In manifests use `image: k3d-myregistry.localhost:5000/my-app:v1`.

## Kubeconfig
```bash
k3d kubeconfig get demo                       # print it
k3d kubeconfig merge demo -d                  # merge into ~/.kube/config and switch context
k3d kubeconfig merge --all -d
kubectl config get-contexts
kubectl config use-context k3d-demo
kubectl cluster-info
```

> **Security:** the kubeconfig grants full access to the cluster. Never commit or share it.

## Config File
```bash
k3d config init                          # writes k3d-default.yaml
k3d cluster create --config k3d.yaml
k3d config migrate old.yaml new.yaml
```

```yaml
apiVersion: k3d.io/v1alpha5
kind: Simple
metadata:
  name: demo
servers: 1
agents: 2
ports:
  - port: 8081:80
    nodeFilters:
      - loadbalancer
```

## Other Commands
```bash
k3d version
k3d completion bash          # also zsh, fish, powershell
k3d <command> --help
k3d cluster create demo --verbose      # debug output (--trace for more)
```

## Troubleshooting
```bash
docker ps -a                           # are the node containers up?
docker logs k3d-demo-server-0          # server logs
docker exec -it k3d-demo-server-0 sh   # shell inside a node
```
