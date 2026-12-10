# Section 10: Configuring Applications

> *"Keep configuration separate from code, makes applications portable and maintainable."*

## Ways to Configure Applications
- **ConfigMaps** for non-sensitive configuration data.
- **Secrets** for sensitive data (passwords, tokens, keys).
- Inject configuration as **environment variables** or **mounted files**.
- Keeps the application configurable across environments (dev, staging, prod).

**Tip:** never store secrets in plain text inside your application code or container image.

## ConfigMap vs Secret

| Feature | ConfigMap | Secret |
|---|---|---|
| Purpose | Non-sensitive data | Sensitive data |
| Data format | Plain text | Base64 encoded |
| Use cases | Environment variables, config files | Passwords, API keys, tokens |
| Security | Not encrypted (but restricted via RBAC) | Base64 (use encryption at rest) |
| Example | `APP_ENV=production` | `DB_PASSWORD=*******` |
| Object | `kind: ConfigMap` | `kind: Secret` |

## When to Use
- **ConfigMap**: app settings, feature flags, URLs.
- **Secret**: credentials, private keys, tokens.
- Both can be used together in the same application.

## Example: ConfigMap in a Pod
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "production"
  LOG_LEVEL: "debug"
---
apiVersion: v1
kind: Pod
metadata:
  name: configmap-pod
spec:
  containers:
    - name: app
      image: nginx
      env:
        - name: APP_ENV
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_ENV
```

## Example: Secret in a Pod
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  DB_USER: YWRtaW4=
  DB_PASSWORD: cGFzc3dvcmQxMjM=
---
apiVersion: v1
kind: Pod
metadata:
  name: secret-pod
spec:
  containers:
    - name: app
      image: nginx
      env:
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: DB_USER
```

> **Extra tip:** `envFrom` injects every key at once. Environment variables don't update when the ConfigMap or Secret changes (restart with `kubectl rollout restart deployment <name>`); mounted files do update, except with `subPath`.

## Useful Commands
```bash
kubectl create configmap <name> --from-literal=KEY=value
kubectl create secret generic <name> --from-literal=KEY=value
kubectl get configmaps
kubectl get secrets
kubectl describe configmap <name>
kubectl describe secret <name>
```

> **k3d:** K3s can encrypt Secrets at rest:
> ```bash
> k3d cluster create --k3s-arg "--secrets-encryption@server:*"
> ```

## Key Takeaway
Use ConfigMaps and Secrets to make applications configurable, portable and secure across environments.
