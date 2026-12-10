# Section 7: ConfigMaps and Secrets

> *"Keep configuration flexible and sensitive data secure."*

## Why ConfigMaps and Secrets?
- Applications need configuration data: environment variables, properties or config files.
- Storing it inside container images makes them less flexible and less secure.
- Kubernetes manages configuration separately with **ConfigMaps** (non-sensitive) and **Secrets** (sensitive).

**Memory tip:** ConfigMap = normal configuration, Secret = sensitive (keep it encrypted).

## ConfigMap
- Stores non-sensitive configuration data.
- Used as environment variables or mounted as files.
- Separates configuration from application code.

```yaml
apiVersion: v1            # API version
kind: ConfigMap           # type of object
metadata:
  name: app-config        # name of configmap
data:                     # key-value pairs
  APP_ENV: "production"   # environment
  APP_PORT: "8080"        # port
  LOG_LEVEL: "debug"      # log level
```

## Secret
- Stores sensitive data: passwords, API keys, tokens.
- Stored in an encoded format (base64).
- Used as environment variables or mounted as files.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  DB_USER: YWRtaW4=                  # base64 of "admin"
  DB_PASSWORD: cGFzc3dvcmQxMjM=      # base64 of "password123"
```

> **Security:** base64 is **not encryption**; anyone can decode it. Never commit real Secret manifests to Git.

## ConfigMap vs Secret

| Feature | ConfigMap | Secret |
|---|---|---|
| Purpose | Non-sensitive data | Sensitive data |
| Data format | Plain text | Base64 encoded |
| Use cases | App config, env vars, config files | Passwords, API keys, tokens, certificates |
| Security | Not for sensitive data | More secure (can be encrypted) |
| Size limit | 1 MB | 1 MB |
| Type | ConfigMap | `Opaque`, TLS, docker-registry, etc. |

## Useful Commands
```bash
# ConfigMap
kubectl create configmap my-config \
  --from-literal=APP_ENV=prod
kubectl get configmaps
kubectl describe configmap <name>

# Secret
kubectl create secret generic db-secret \
  --from-literal=DB_USER=admin \
  --from-literal=DB_PASSWORD=pass123
kubectl get secrets
kubectl describe secret <name>
```

> **Extra tip:** read a value back with
> `kubectl get secret db-secret -o jsonpath='{.data.DB_USER}' | base64 -d`.
> Passwords typed with `--from-literal` end up in your shell history.

## Key Takeaway
Use ConfigMaps for configuration and Secrets for sensitive data.
