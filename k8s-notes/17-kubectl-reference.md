# Section 17: kubectl Reference

> Collects the `kubectl` commands from the other sections, plus extra ones not in the course images.

## Basics

### Syntax
```
kubectl <verb> <resource> [name] [flags]
```

| Short name | Resource |
|---|---|
| `po` | pods |
| `deploy` | deployments |
| `rs` | replicasets |
| `svc` | services |
| `ns` | namespaces |
| `no` | nodes |
| `cm` | configmaps |
| `ing` | ingresses |
| `netpol` | networkpolicies |
| `pv`, `pvc` | persistentvolumes, persistentvolumeclaims |
| `sc` | storageclasses |
| `hpa` | horizontalpodautoscalers |

### Common Flags

| Flag | Meaning |
|---|---|
| `-n <namespace>` | Run in a namespace |
| `-A` | All namespaces |
| `-o wide` / `yaml` / `json` | Output format |
| `-l app=backend` | Filter by label |
| `-w` | Watch for changes |
| `-f <file>` | Use a file, folder or URL |
| `--dry-run=client -o yaml` | Generate YAML without creating anything |

### Help
```bash
kubectl explain pod                      # fields of a resource
kubectl explain deployment.spec.strategy # drill into a field
kubectl api-resources                    # all resource types
kubectl <command> --help
source <(kubectl completion bash)        # autocompletion (also zsh)
```

## Cluster and Context
```bash
kubectl cluster-info                     # verify the connection
kubectl version
kubectl config get-contexts              # list clusters/contexts
kubectl config current-context
kubectl config use-context <context>     # switch cluster
kubectl config set-context --current --namespace=<name>
```

## Viewing Resources
```bash
kubectl get all                          # common resources (not everything)
kubectl get all -n <namespace>
kubectl get nodes
kubectl get namespaces                   # or: kubectl get ns
kubectl get pods
kubectl get pods -A
kubectl get pods -o wide                 # IPs and nodes
kubectl get pods -l app=backend
kubectl get deployments
kubectl get replicasets
kubectl get services                     # or: kubectl get svc
kubectl get endpoints
kubectl get endpointslices
kubectl get ingress
kubectl get networkpolicy
kubectl get configmaps
kubectl get secrets
kubectl get storageclass
kubectl get pv,pvc
kubectl describe <resource> <name>       # detailed info and events
```

## Applying YAML Files
```bash
kubectl apply -f deployment.yaml         # create or update
kubectl apply -f manifests/              # every manifest in a folder
kubectl apply -f <url>                   # from a URL (read it first)
kubectl diff -f deployment.yaml          # preview changes
kubectl get -f deployment.yaml           # check what the file created
kubectl delete -f deployment.yaml        # remove what the file defines
```

## Creating Without YAML
```bash
kubectl create namespace <name>
kubectl create deployment <name> --image=<image>
kubectl create deployment <name> --image=<image> --dry-run=client -o yaml
kubectl expose deployment <name> --port=80 --target-port=8080
kubectl create configmap <name> --from-literal=KEY=value
kubectl create secret generic <name> --from-literal=KEY=value
kubectl run tmp --image=busybox -it --rm --restart=Never -- sh   # throwaway pod
```

## Editing and Deleting
```bash
kubectl edit deployment <name>
kubectl set image deployment/<name> <container>=<image>:<tag>
kubectl label namespace dev pod-security.kubernetes.io/enforce=restricted
kubectl label pod <name> tier=web
kubectl annotate pod <name> note="text"
kubectl patch deployment <name> -p '{"spec":{"replicas":2}}'

kubectl delete pod <name>
kubectl delete deployment <name>
kubectl delete svc <name>
kubectl delete namespace <name>          # deletes everything inside
```

> Changes made with `edit`, `set`, `scale` or `patch` are not saved to your YAML files.

## Scaling and Rollouts
```bash
kubectl scale deployment <name> --replicas=5
kubectl autoscale deployment <name> --min=2 --max=5      # HorizontalPodAutoscaler
kubectl rollout status deployment <name>
kubectl rollout history deployment <name>
kubectl rollout undo deployment <name>                   # previous version
kubectl rollout undo deployment <name> --to-revision=2
kubectl rollout restart deployment <name>                # recreate pods
```

## Logs, Shell and Files
```bash
kubectl logs <pod>
kubectl logs -f <pod>                    # follow
kubectl logs <pod> -c <container>        # one container
kubectl logs <pod> --previous            # the container that crashed
kubectl logs deployment/<name>
kubectl exec -it <pod> -- sh             # shell inside a container
kubectl exec <pod> -- env                # run one command
kubectl cp <pod>:/path/file ./file       # copy out (needs tar in the container)
kubectl cp ./file <pod>:/path/file       # copy in
```

## Port Forwarding
```bash
kubectl port-forward pod/<pod> 8080:80           # local 8080 to pod port 80
kubectl port-forward svc/<service> 8080:80       # 80 is the Service port
kubectl port-forward deployment/<name> 8080:80
```
- Reach the app at `http://localhost:8080`; stop with `Ctrl+C`.
- For debugging only. It listens on localhost by default and connects to a single pod, even through a Service, so there is no load balancing.

## Debugging and Monitoring
```bash
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl debug -it <pod> --image=busybox --target=<container>
kubectl wait --for=condition=Ready pod/<pod> --timeout=60s
kubectl top pod                          # needs metrics-server
kubectl top node
```

| Problem | Start with |
|---|---|
| Pod `Pending` | `kubectl describe pod <pod>` (events, capacity) |
| `ImagePullBackOff` / `ErrImagePull` | `kubectl describe pod <pod>` (image name, registry access) |
| `CrashLoopBackOff` | `kubectl logs <pod> --previous` |
| Service not reachable | `kubectl get endpointslices`, check selector labels |
| PVC not bound | `kubectl describe pvc <name>` |

## Secrets and Permissions
```bash
kubectl get secret <name> -o jsonpath='{.data.KEY}' | base64 -d
kubectl auth can-i create pods
kubectl auth can-i --list -n <namespace>
```

> **Security:** decoded values stay visible in your terminal scrollback.

## Node Maintenance
```bash
kubectl cordon <node>                            # no new pods on the node
kubectl drain <node> --ignore-daemonsets         # evict pods
kubectl uncordon <node>                          # allow pods again
```

> `drain` removes running pods. It refuses pods using `emptyDir` unless you add `--delete-emptydir-data`, which destroys that data.
