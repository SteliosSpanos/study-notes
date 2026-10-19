# Section 2: Configuration Basics

## Directives
- Config is made of **directives**. Two kinds:
  1. **Simple directive** — name + parameters, ends with `;`
  2. **Block directive** — name + parameters + `{ ... }` containing other directives. A block that contains other directives is called a **context**.
```nginx
worker_processes auto;          # simple directive

events {                        # block directive / context
    worker_connections 1024;
}
```
- Forgetting the `;` is the #1 syntax error → `nginx -t` reports `unexpected "}"` or `directive "..." is not terminated by ";"`.
- Comments start with `#`.
- Every directive is only allowed in certain contexts. The docs (`nginx.org/en/docs/`) list a **Context:** line for each directive.

## Contexts (Hierarchy)
```nginx
# main context (top level): global settings
user www-data;
worker_processes auto;
error_log /var/log/nginx/error.log warn;
pid /run/nginx.pid;

events {
    # connection handling
    worker_connections 1024;
}

http {
    # everything HTTP: applies to all servers below
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    access_log    /var/log/nginx/access.log;
    sendfile      on;

    server {
        # one virtual host
        listen 80;
        server_name example.com;

        location / {
            # how to handle a set of URIs
            root /var/www/example;
        }
    }
}

# stream { ... }   # optional: raw TCP/UDP proxying (databases, DNS, etc.)
```

| Context | Purpose |
|---|---|
| main | Process-level settings: user, workers, pid, error log, modules |
| `events` | Connection processing (`worker_connections`) |
| `http` | All HTTP settings, shared by every `server` |
| `server` | A virtual host — one site/domain/port |
| `location` | Rules for a matching URI path, inside a `server` |
| `upstream` | Group of backend servers (inside `http`) |
| `stream` | Layer 4 TCP/UDP proxying (separate from `http`) |

## Inheritance
- Directives set in an **outer** context are **inherited** by inner contexts, unless the inner context sets the same directive itself (then it **overrides** completely).
```nginx
http {
    gzip on;                       # inherited by all servers/locations

    server {
        root /var/www/site;        # inherited by every location in this server

        location /downloads/ {
            gzip off;              # overrides only here
        }
    }
}
```
- **Array directives gotcha** (`add_header`, `proxy_set_header`): if a child context defines **even one** of them, it does **not** inherit **any** of the parent's. You must repeat them all.
```nginx
server {
    add_header X-Frame-Options DENY;

    location /api/ {
        add_header X-Api-Version 2;
        # X-Frame-Options is NOT sent here anymore!
    }
}
```
- Fix: put shared headers in a snippet and `include` it in each place.

## include
- Splits config into files. Supports globs.
```nginx
http {
    include /etc/nginx/mime.types;
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```
- Reusable snippet example:
```nginx
# /etc/nginx/snippets/security-headers.conf
add_header X-Content-Type-Options nosniff always;
add_header X-Frame-Options DENY always;
add_header Referrer-Policy strict-origin-when-cross-origin always;
```
```nginx
server {
    include snippets/security-headers.conf;
}
```
- Relative paths in `include` are relative to the config prefix (usually `/etc/nginx/`).

## Variables
- Built-in variables start with `$`. They are evaluated **per request**.

| Variable | Value |
|---|---|
| `$host` | Host header (or server name if missing), lowercased, no port |
| `$http_host` | Raw Host header, including port |
| `$uri` | Current normalized URI (decoded, no query string; can change after rewrites) |
| `$request_uri` | Original full URI **with** query string, as sent by the client |
| `$args` / `$query_string` | Query string |
| `$arg_name` | Value of query parameter `name` |
| `$http_<header>` | Any request header, e.g. `$http_user_agent`, `$http_x_forwarded_for` |
| `$remote_addr` | Client IP (of the direct peer) |
| `$scheme` | `http` or `https` |
| `$request_method` | GET, POST... |
| `$status` | Response status code (logging) |
| `$request_time` | Total request time in seconds (logging) |
| `$upstream_response_time` | Time the backend took (logging) |

- Custom variables with `set` and `map`:
```nginx
set $backend "app:3000";

# map lives in http context: computes a variable from another one
map $http_user_agent $is_bot {
    default        0;
    ~*(bot|crawl)  1;
}
```
- `map` is evaluated lazily (only when the variable is used) → cheap. Prefer `map` over chains of `if`.

## Units
- Sizes: `k`/`K`, `m`/`M`, `g`/`G` → `client_max_body_size 10m;`
- Times: `ms`, `s`, `m`, `h`, `d`, `w`, `M`, `y` → `proxy_read_timeout 60s;`, `expires 30d;`

## A Complete Minimal nginx.conf
```nginx
user  nginx;
worker_processes  auto;

error_log  /var/log/nginx/error.log notice;
pid        /run/nginx.pid;

events {
    worker_connections  1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';
    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    keepalive_timeout  65;

    include /etc/nginx/conf.d/*.conf;
}
```
- Good practice: **don't** put sites in `nginx.conf`. Keep it for global settings; one file per site in `conf.d/` or `sites-available/`.

## Workflow
```bash
sudo nginx -t                              # syntax check
sudo nginx -T | less                       # see the merged config
sudo nginx -T | grep -n "server_name"      # find which file defines what
sudo systemctl reload nginx
```

## Key Takeaways
| Concept | Summary |
|---|---|
| `;` | Every simple directive ends with one |
| Contexts | main → events / http → server → location |
| Inheritance | Outer values flow inward unless overridden |
| `add_header` / `proxy_set_header` | Defining one in a child drops ALL parent ones |
| `include` | Split config into files/snippets |
| `map` | Preferred way to compute conditional variables |
