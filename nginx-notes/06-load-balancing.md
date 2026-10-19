# Section 6: Load Balancing

## upstream Block
- An `upstream` defines a **named group** of backend servers. `proxy_pass` then points at the group name instead of a single address.
```nginx
http {
    upstream backend {
        server 10.0.0.11:3000;
        server 10.0.0.12:3000;
        server 10.0.0.13:3000;
    }

    server {
        listen 80;
        location / {
            proxy_pass http://backend;
            proxy_set_header Host $host;
        }
    }
}
```
- Default method: **round robin** — requests go to each server in turn.

## Load Balancing Methods
| Method | Directive | How it picks | Good for |
|---|---|---|---|
| Round robin | *(default)* | Next server in turn (respects weights) | Similar servers, short similar requests |
| Least connections | `least_conn;` | Server with fewest active connections | Requests with very different durations |
| IP hash | `ip_hash;` | Hash of client IP → same client hits same server | Simple "sticky sessions" |
| Generic hash | `hash $key [consistent];` | Hash of any variable | Caches (same URL → same server), custom stickiness |
| Random | `random two least_conn;` | Pick 2 at random, use the less loaded | Many nginx instances balancing the same pool |

```nginx
upstream backend {
    least_conn;
    server app1:3000;
    server app2:3000;
}

upstream cache_nodes {
    hash $request_uri consistent;   # "consistent" = ketama: adding/removing a node only remaps ~1/N of keys
    server cache1:6081;
    server cache2:6081;
}
```
- `ip_hash` gotcha: many users behind one NAT/corporate IP all land on the same server.
- Better long-term: make the app **stateless** (sessions in Redis/DB), then plain round robin or least_conn works everywhere.

## Server Parameters
```nginx
upstream backend {
    server app1:3000 weight=3;                     # gets 3x the traffic
    server app2:3000;                              # weight=1 (default)
    server app3:3000 max_fails=3 fail_timeout=30s; # passive health check
    server app4:3000 backup;                       # only used when all others are down
    server app5:3000 down;                         # temporarily removed (keeps ip_hash mapping)
    server app6:3000 max_conns=100;                # limit concurrent connections to this server
}
```

## Health Checks (Passive)
- Open-source Nginx only has **passive** checks: it notices failures on **real** requests.
- `max_fails=3 fail_timeout=30s` → if 3 attempts fail within 30s, mark the server unavailable for 30s, then try it again.
- What counts as a failure is controlled by `proxy_next_upstream`:
```nginx
location / {
    proxy_pass http://backend;
    proxy_next_upstream error timeout http_502 http_503;   # retry on the next server
    proxy_next_upstream_tries 2;                           # don't retry forever
    proxy_connect_timeout 2s;                              # fail fast on a dead host
}
```
- Default is `error timeout` (connection errors only, not 5xx responses).
- **Careful:** non-idempotent requests (POST, PATCH, LOCK) are **not** retried by default after being sent — good, a retry could create duplicate orders. Only add `non_idempotent` if the backend is safe for it.
- **Active** health checks (nginx sends its own probe requests to `/health`) need **NGINX Plus** or a third-party module. Alternatives: orchestrator health checks (Docker/Kubernetes) that remove unhealthy containers.

## Keepalive to Upstreams
- By default, Nginx opens a **new TCP connection** to the backend for every request (HTTP/1.0 style). Under load this wastes time and can exhaust ephemeral ports (`TIME_WAIT` pile-up).
```nginx
upstream backend {
    server app1:3000;
    server app2:3000;
    keepalive 32;          # idle connections cached PER WORKER
}

server {
    location / {
        proxy_pass http://backend;
        proxy_http_version 1.1;           # required: keepalive needs HTTP/1.1
        proxy_set_header Connection "";   # required: clear "Connection: close"
        proxy_set_header Host $host;
    }
}
```
- All three parts are needed — `keepalive` alone does nothing.

## Scaling with Docker Compose
```bash
docker compose up -d --scale app=3
```
- Docker DNS returns **all** container IPs for the service name `app`.
- If nginx resolves `app` at startup, it gets all 3 IPs and round-robins between them automatically:
```nginx
upstream backend {
    server app:3000;     # expands to every IP the name resolves to (at startup)
}
```
- But scaling **after** nginx started won't be noticed until reload. Use `resolve` (nginx 1.27.3+) with a `resolver`, or reload nginx after scaling:
```bash
docker compose exec nginx nginx -s reload
```

## Layer 4 (TCP/UDP) Load Balancing
- The `stream` module proxies raw TCP/UDP — databases, MQTT, DNS, etc. Lives **next to** `http`, not inside it.
```nginx
stream {
    upstream postgres {
        server db1:5432;
        server db2:5432 backup;
    }
    server {
        listen 5432;
        proxy_pass postgres;
        proxy_connect_timeout 2s;
    }
}
```
- No HTTP features here (no headers, locations, paths) — it only sees bytes.
- Some distro packages ship `stream` as a dynamic module: `load_module modules/ngx_stream_module.so;` at the top of nginx.conf.

## Verifying Distribution
```bash
# Have each backend return its hostname, then:
for i in $(seq 1 10); do curl -s http://localhost/whoami; echo; done

# Log which backend handled each request
log_format upstreamlog '$remote_addr "$request" $status upstream=$upstream_addr rt=$upstream_response_time';
access_log /var/log/nginx/upstream.log upstreamlog;
```

## Key Takeaways
| Concept | Summary |
|---|---|
| `upstream` | Named pool of backends used by `proxy_pass` |
| Methods | round robin (default), `least_conn`, `ip_hash`, `hash`, `random` |
| Passive health | `max_fails` + `fail_timeout`, retries via `proxy_next_upstream` |
| Active health | NGINX Plus only (or orchestrator) |
| Keepalive | `keepalive N` + HTTP/1.1 + empty `Connection` header |
| Stateless apps | Best way to avoid sticky-session hacks |
| `stream` | Layer 4 TCP/UDP balancing |
