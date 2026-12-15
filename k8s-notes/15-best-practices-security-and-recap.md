# Section 15: Best Practices, Security and Recap

> *"Learn, Apply, Automate, Scale. Keep Exploring!"*

## Best Practices
- Use declarative configuration (YAML).
- Keep resources small and focused.
- Use labels and annotations effectively.
- Use namespaces to isolate environments.
- Set resource **requests and limits**.
- Use **liveness and readiness probes**.
- Keep container images minimal (e.g. distroless).
- Use ConfigMaps and Secrets (don't hardcode values).
- Enable RBAC and least-privilege access.
- Monitor your cluster (metrics, logs, alerts).
- Automate deployments using CI/CD.
- Keep your cluster and images updated.

## Security Best Practices

| Area | Best Practice |
|---|---|
| Access Control | Use RBAC, avoid `cluster-admin` |
| Secrets | Kubernetes Secrets or an external manager (e.g. AWS Secrets Manager) |
| Pod Security | Pod Security Standards (`restricted`) |
| Network Security | NetworkPolicies |
| Image Security | Scan images (Trivy, Docker Scout) |
| Runtime Security | Read-only root filesystem, run as non-root |
| Audit and Logging | Enable audit logs |
| Updates | Keep Kubernetes, OS and containers updated |

> **Extra tip:** enforce the restricted standard on a namespace with a label:
> `kubectl label namespace dev pod-security.kubernetes.io/enforce=restricted`

## Production Checklist
- [ ] Use namespaces
- [ ] Set resource requests and limits
- [ ] Configure liveness and readiness probes
- [ ] Use ConfigMaps and Secrets
- [ ] Enable RBAC (least privilege)
- [ ] Set up monitoring and alerting
- [ ] Use NetworkPolicies
- [ ] Automate deployments (CI/CD)
- [ ] Back up critical data (etcd, manifests)
- [ ] Keep cluster updated

## Common Interview Questions
1. What is a Pod in Kubernetes?
2. How does a Deployment work?
3. What is the difference between a Service and an Ingress?
4. What are ConfigMaps and Secrets?
5. How does Kubernetes achieve self-healing?
6. What is a StatefulSet vs a Deployment?
7. How do you secure a Kubernetes cluster?
8. What is a PersistentVolume and a PersistentVolumeClaim?
9. How does a Horizontal Pod Autoscaler work?
10. What are NetworkPolicies?

> **Extra tip:** questions 6 and 9 aren't covered earlier. A **StatefulSet** gives each Pod a stable name and its own storage (databases); see Section 8, and Section 6 for the headless Service it uses. A **HorizontalPodAutoscaler** changes the replica count based on metrics such as CPU usage, and needs resource requests and metrics-server.

## Key Takeaways
- Kubernetes helps you run, scale and manage containerized applications.
- Use the right object for the right use case.
- Follow best practices for security, reliability and observability.
- Keep exploring the ecosystem (Helm, GitOps, Service Mesh).

## Next Steps
- Practise on a real cluster (local or cloud).
- Explore **Helm** (package manager for Kubernetes).
- Learn **GitOps** (ArgoCD / Flux).
- Explore **Service Mesh** (Istio / Linkerd).
- Try a managed service (EKS / GKE / AKS).
- Build and deploy your own project.
- Contribute to open source.

## Useful Resources
- Official docs: https://kubernetes.io/docs
- Killer.sh: https://killer.sh
- Playground: https://labs.play-with-k8s.com
- Helm: https://helm.sh
- CKA/CKAD practice: https://kodekloud.com
- Monitoring (Prometheus): https://prometheus.io
- Logging (ELK / Loki): https://grafana.com
- k3d (extra): https://k3d.io

> *"Kubernetes is not just a tool, it's a way to build, deploy and operate applications at scale."*
