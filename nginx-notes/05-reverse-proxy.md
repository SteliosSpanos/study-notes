# Section 5: Reverse Proxy

## Forward Proxy vs Reverse Proxy
- **Forward proxy**: sits in front of **clients**, makes requests to the internet on their behalf (corporate proxy, VPN-like). The server sees the proxy, not the client.
- **Reverse proxy**: sits in front of **servers**. Clients talk to the proxy thinking it is the server; the proxy forwards to one or more backends. The client sees the proxy, not the backend.

Why put Nginx in front of an app:
- One public entry point (ports 80/443) for many apps
- TLS termination in one place
- Serve static files directly; only dynamic requests reach the app
- Buffers slow clients so app workers aren't tied up
- Load balancing, caching, rate limiting, compression
- Backend app doesn't need to run as root or be exposed publicly

## Basic Reverse Proxy
```nginx
server {
    listen 80;
    server_name app.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
- Make the app listen on `127.0.0.1` only, so it's reachable **only** through Nginx.

## Forwarded Headers
- Without these, the backend sees **every request coming from Nginx** (127.0.0.1) and the wrong host/scheme.

| Header | Purpose |
|---|---|
| `Host $host` | By default Nginx sends `Host: <proxy_pass host>` (e.g. `127.0.0.1:3000`). Apps that build URLs or do virtual hosting need the original |
| `X-Real-IP $remote_addr` | Client IP |
| `X-Forwarded-For $proxy_add_x_forwarded_for` | Appends client IP to any existing chain: `client, proxy1, proxy2` |
| `X-Forwarded-Proto $scheme` | Tells app if the original request was HTTPS (for redirects, secure cookies) |

- Put them in a snippet (`snippets/proxy-headers.conf`) and `include` it — remember a child `proxy_set_header` drops all inherited ones.
- The app framework must be told to **trust** the proxy (Express `app.set('trust proxy', 1)`, Django `SECURE_PROXY_SSL_HEADER`, etc.).

> **Security:** `X-Forwarded-For` can be **forged** by the client (they can send their own). Only trust it from known proxies. If Nginx is behind another proxy/CDN, use the `realip` module:
> ```nginx
> set_real_ip_from 10.0.0.0/8;          # your load balancer / CDN ranges only
> real_ip_header   X-Forwarded-For;
> real_ip_recursive on;
> ```

## proxy_pass and the Trailing Slash (very important)
- **No URI** after host:port → the **original** URI is passed unchanged.
- **With a URI** (even just `/`) → the part matching the `location` is **replaced** by that URI.

```nginx
location /api/ {
    proxy_pass http://backend;         # no URI
}
# /api/users  →  http://backend/api/users

location /api/ {
    proxy_pass http://backend/;        # URI = "/"
}
# /api/users  →  http://backend/users      (prefix /api/ stripped)

location /api/ {
    proxy_pass http://backend/v2/;
}
# /api/users  →  http://backend/v2/users
```
- Keep slashes consistent between `location` and `proxy_pass`. `location /api` + `proxy_pass http://backend/;` turns `/api/users` into `//users`.
- With a regex location or inside `if`, `proxy_pass` **cannot** have a URI part (nginx -t errors). Use `rewrite ... break;` before it instead.

## Proxying to Docker Containers
- In Docker Compose, Nginx reaches services by **service name** on the shared network (see Docker notes, Section 7):
```yaml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - app
  app:
    build: ./app
    # no "ports:" → only reachable via nginx
```
```nginx
server {
    listen 80;
    location / {
        proxy_pass http://app:3000;
        include /etc/nginx/proxy-headers.conf;   # if you mount it
    }
}
```
- **Gotcha:** Nginx resolves hostnames in `proxy_pass` **once at startup**.
  - If `app` doesn't exist yet → Nginx refuses to start: `host not found in upstream "app:3000"`.
  - If the container is recreated with a new IP → Nginx keeps using the old IP → **502**.
- Fix: use a variable + Docker's embedded DNS, which forces runtime resolution:
```nginx
resolver 127.0.0.11 valid=10s;      # Docker's internal DNS server
location / {
    set $upstream http://app:3000;
    proxy_pass $upstream;
}
```
  - Note: with a variable, the trailing-slash URI replacement rule above no longer applies — the URI is passed as you write it.
- Newer nginx versions (1.27.3+) also support `server app:3000 resolve;` inside an `upstream` block (with a `resolver` set) for the same effect.

## WebSockets
- WebSocket starts as HTTP and asks to **Upgrade**. Nginx doesn't forward hop-by-hop headers by default, so you must pass them explicitly:
```nginx
http {
    map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      close;
    }

    server {
        location /ws/ {
            proxy_pass http://127.0.0.1:3000;
            proxy_http_version 1.1;
            proxy_set_header Upgrade    $http_upgrade;
            proxy_set_header Connection $connection_upgrade;
            proxy_set_header Host       $host;
            proxy_read_timeout 1h;      # default 60s would kill idle sockets
        }
    }
}
```

## Timeouts
```nginx
proxy_connect_timeout 5s;     # establish TCP connection to backend (default 60s)
proxy_send_timeout    60s;    # between two writes to the backend
proxy_read_timeout    60s;    # between two reads from the backend (NOT total time)
```
- Backend slower than `proxy_read_timeout` → **504 Gateway Timeout**.
- Long reports/exports: raise it only for that location, not globally.

## Buffering
```nginx
proxy_buffering on;           # default: nginx reads the whole response fast, then feeds the slow client
proxy_buffers 16 16k;
proxy_buffer_size 16k;        # for response headers; raise if "upstream sent too big header"
```
- Buffering frees the backend quickly — good for normal apps.
- Turn it **off** for streaming (Server-Sent Events, LLM token streams, long polling):
```nginx
location /events {
    proxy_pass http://app:3000;
    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 1h;
}
```
  - Or the backend can send `X-Accel-Buffering: no` per response.

## Request Body Size
```nginx
client_max_body_size 20m;     # default is 1m → uploads above get "413 Request Entity Too Large"
```

## Other Backends
```nginx
# PHP-FPM (FastCGI, not HTTP)
location ~ \.php$ {
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    fastcgi_pass unix:/run/php/php-fpm.sock;
}

# Python via uWSGI protocol
location / {
    include uwsgi_params;
    uwsgi_pass unix:/run/uwsgi/app.sock;
}

# Unix socket for any HTTP app (no TCP overhead)
location / {
    proxy_pass http://unix:/run/myapp.sock;
}
```

## Key Takeaways
| Concept | Summary |
|---|---|
| Headers | Always set Host, X-Real-IP, X-Forwarded-For, X-Forwarded-Proto |
| Trailing slash | URI in `proxy_pass` replaces the matched location prefix |
| Docker | Use service names; `resolver 127.0.0.11` + variable for runtime DNS |
| WebSockets | `proxy_http_version 1.1` + Upgrade/Connection headers |
| 504 | Backend slower than `proxy_read_timeout` |
| Streaming | `proxy_buffering off` |
| 413 | Raise `client_max_body_size` |
