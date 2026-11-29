# Section 2: Introduction to Debugging

## Self-Healing
- Kubernetes is a **self-healing** system: usually nothing has to be done when a Pod or container fails.
- Sometimes you do need to intervene, or the problem is in your own configuration. (How Kubernetes works internally is covered in Chapter 6.)

## Debugging Strategy
- **Eliminate possibilities one by one.**
- Be **systematic** and **question everything**.

## Core Tools

| Tool | Use |
|---|---|
| `kubectl describe` | Detailed information about almost any resource, including events |
| `kubectl logs` | Output of the (possibly broken) application |
| `kubectl delete` | Deletes a resource; a Pod owned by a Deployment is automatically replaced |
| **Lens / Freelens** | Graphical "Kubernetes IDE" |

## Walkthrough
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes-hy/material-example/master/app1/manifests/deployment.yaml
```

> **Security:** read a remote manifest before applying it.

### Describe the Deployment
```bash
kubectl describe deployment hashgenerator-dep
```

| Field | Tells you |
|---|---|
| `Selector` | Labels the Deployment uses to find its Pods |
| `Replicas` | Desired / updated / total / available / unavailable counts |
| `StrategyType` | How updates are rolled out (`RollingUpdate`) |
| `Pod Template` | Image, ports, environment, mounts |
| `Conditions` | Whether the Deployment is `Available` and `Progressing` |
| `NewReplicaSet` | ReplicaSet currently managing the Pods |
| `Events` | What happened recently — **often the place to look for errors** |

### Describe the Pod
```bash
kubectl get pods                    # find the Pod name
kubectl describe pod <pod-name>
```

Events of a healthy startup:

| Reason | From | Meaning |
|---|---|---|
| `Scheduled` | `default-scheduler` | Pod assigned to a node |
| `Pulling` | `kubelet` | Image download started |
| `Pulled` | `kubelet` | Image available on the node |
| `Created` | `kubelet` | Container created |
| `Started` | `kubelet` | Container running |

- The **scheduler** only picks the node; the **kubelet** on that node pulls the image and starts the container.

### Read the Logs
```bash
kubectl logs <pod-name>
kubectl logs -f <pod-name>          # follow live output
kubectl logs --previous <pod-name>  # output of the previous, crashed container
```
- Logs show whether the application is actually doing what it should.

### Cluster Events
```bash
kubectl get events
kubectl get events --sort-by=.metadata.creationTimestamp
```

## Common Pod Problems

| Status | Likely cause | Check |
|---|---|---|
| `Pending` | No node can take the Pod (e.g. not enough resources) | `describe pod` events |
| `ErrImagePull` / `ImagePullBackOff` | Wrong image name or tag, or no access to the registry | `describe pod` events |
| `CrashLoopBackOff` | Container keeps exiting | `logs --previous` |

## Lens
- **Lens** requires an account. **Freelens** is the free, open-source alternative with no login.
- Add the cluster first. If it isn't in the dropdown, paste the kubeconfig as a custom one:
```bash
kubectl config view --minify --raw     # current context only, including credentials
```

> **Security:** `--raw` prints the **client certificate and key** in plain text. Never paste the output into chats, issues, or commits.

### Views
- **Workloads → Overview**: resource status at the top, events at the bottom (same data as `kubectl get events`).
- **Workloads → Pods → (select a Pod)**: same information as `kubectl describe`, plus actions:
  - attach to the Pod
  - open a terminal in a container
  - show logs
  - edit the Pod
  - delete the resource
- Advantage over the terminal: the view **updates in real time**, so you can watch objects appear, change, and disappear.
- Try deleting and reapplying the Deployment while watching the events.

> **Gotcha:** editing resources in Lens is an imperative change — the manifest files no longer match the cluster.

## Key Takeaways
| Concept | Summary |
|---|---|
| Method | Be systematic, eliminate possibilities one by one |
| `describe` | Resource details; check `Events` for errors |
| `logs` | Application output; `-f` to follow, `--previous` after a crash |
| `delete` | Pods owned by a Deployment are recreated |
| `get events` | Cluster-wide record of what happened |
| Lens / Freelens | Live graphical view of the cluster |
