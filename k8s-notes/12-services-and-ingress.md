# Section 12: Services and Ingress

> *"Expose your applications to the world, but keep them secure and controllable."*

## What is a Service?
- Provides a **stable network endpoint** to access Pods.
- Pods are ephemeral (their IPs change), so a Service gives a fixed IP (ClusterIP) or DNS name.
- Load balances traffic to healthy Pods using labels.
- Types: `ClusterIP`, `NodePort`, `LoadBalancer`, `ExternalName`.

## Why Use a Service?
- Pods can be created, deleted or rescheduled.
- Provides a stable way to access them.
- Enables load balancing across multiple replicas.
- Allows internal or external access.

**Memory tip:** Service = Stable Access, Ingress = Smart Routing. Service connects, Ingress directs.

```
Client (pod / user) → Service (load balances) → Pod (v1), Pod (v2), Pod (v3)
```

## Types of Services

| Type | Description | Use Case | Accessible From |
|---|---|---|---|
| `ClusterIP` | Default, internal IP in cluster | Internal communication | Inside cluster only |
| `NodePort` | Static port on each node's IP | Development / testing | Outside (`NodeIP:Port`) |
| `LoadBalancer` | External load balancer (cloud provider) | Production (cloud) | Internet |
| `ExternalName` | Maps service to an external DNS | External service (e.g. database) | External (via DNS) |

## Example: Service YAML (ClusterIP)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ClusterIP
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80            # Service port
      targetPort: 8080    # Container port
```

## What is Ingress?
- Manages external **HTTP/HTTPS** access to services inside the cluster.
- Provides routing rules based on host or path.
- Supports SSL/TLS termination, path-based and host-based routing.
- Requires an **Ingress Controller** (e.g. NGINX, AWS ALB).

## Example: Ingress YAML
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo-ingress
spec:
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-service
                port:
                  number: 80
```

> **Extra tip:** the community **ingress-nginx** controller was retired in March 2026. For new setups use another controller, or look at the **Gateway API**, the successor to Ingress.

> **k3d:** K3s ships with **Traefik** as the ingress controller. Map port 80 and test the host rule without DNS:
> ```bash
> k3d cluster create -a 2 -p "8081:80@loadbalancer"
> curl -H "Host: app.example.com" http://localhost:8081
> ```

## Useful Commands
```bash
kubectl get services                  # list all services
kubectl get ingress                   # list ingress resources
kubectl describe service <name>       # service details
kubectl describe ingress <name>       # ingress details
kubectl get endpoints                 # show backend pods
```

## Key Takeaway
Use Services for stable access to Pods, and Ingress for secure and flexible external access over HTTP/HTTPS.
