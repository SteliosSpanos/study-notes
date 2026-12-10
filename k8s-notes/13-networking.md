# Section 13: Networking in Kubernetes

> *"A good network connects containers, a great network keeps them isolated and secure."*

## What is Kubernetes Networking?
- Allows Pods, Services and external clients to communicate with each other.
- Every Pod gets its own IP address.
- Containers in a Pod communicate via `localhost`.
- **Flat network model**: all Pods can reach all other Pods by default.
- Implemented by a **CNI** (Container Network Interface) plugin: Calico, Flannel, Cilium.

**Memory tip:** Networking = Connect (Pods) + Expose (Services) + Secure (NetworkPolicies). CNI makes the magic happen.

```
Pod (10.244.1.2)  ←— direct communication —→  Pod (10.244.1.3)
        ↕                                            ↕
                    Service (ClusterIP)
                            ↕
     Client / External (via Ingress / NodePort / LoadBalancer)
```

## Key Concepts

| Concept | Description |
|---|---|
| Pod Networking | Each Pod gets a unique IP address |
| Service Networking | Stable endpoint to access Pods |
| CNI | Plugin that implements the network |
| Ingress | Manages external HTTP/HTTPS access to services |
| NetworkPolicy | Controls traffic between Pods (firewall rules) |
| DNS | Internal name resolution (e.g. `service-name.namespace.svc`) |

## Types of Service Networking

| Type | Description | Use Case |
|---|---|---|
| `ClusterIP` | Default, internal IP in cluster | Internal communication |
| `NodePort` | Static port on each node's IP | Development / testing |
| `LoadBalancer` | External load balancer (cloud provider) | Production (cloud) |
| `ExternalName` | Maps service to an external DNS | Access external service |

## Ingress vs Service

| Feature | Service | Ingress |
|---|---|---|
| Layer | L4 (TCP/UDP) | L7 (HTTP/HTTPS) |
| Purpose | Expose Pods internally or externally | HTTP/HTTPS routing, host/path based |
| Routing | Basic (IP + port) | Advanced (host, path, TLS, redirects) |
| Example | ClusterIP, NodePort, LoadBalancer | NGINX Ingress, Traefik, AWS ALB |

## Example: NetworkPolicy
Allow traffic to backend Pods only from frontend Pods, on port 80.
```yaml
apiVersion: networking.k8s.io/v1   # API version
kind: NetworkPolicy                # resource type
metadata:
  name: allow-frontend             # policy name
  namespace: default               # namespace
spec:
  podSelector:                     # pods the policy applies to
    matchLabels:
      app: backend
  ingress:
    - from:                        # allow traffic from frontend pods
        - podSelector:
            matchLabels:
              app: frontend
      ports:                       # on port 80
        - protocol: TCP
          port: 80
```

> **Extra tip:** NetworkPolicies only work if the network plugin enforces them (plain Flannel does not). Start from a **default deny** policy, then allow what you need.

> **k3d:** K3s uses Flannel plus its own network policy controller, so this example is enforced out of the box.

## Useful Commands
```bash
kubectl get pods -o wide                     # see pod IPs
kubectl get svc                              # list services
kubectl get ingress                          # list ingress resources
kubectl get networkpolicy                    # list network policies
kubectl describe svc <name>                  # service details
kubectl describe ingress <name>              # ingress details
kubectl describe networkpolicy <name>        # policy details
```

## Key Takeaway
- Pods can communicate with each other directly.
- Services provide stable access to Pods.
- Ingress manages external HTTP/HTTPS traffic.
- NetworkPolicies secure and isolate applications.
- Choose the right CNI plugin for your environment.
