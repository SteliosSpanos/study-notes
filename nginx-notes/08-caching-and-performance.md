# Section 8: Caching and Performance

## Worker Tuning
```nginx
worker_processes auto;            # one worker per CPU core
worker_rlimit_nofile 65535;       # max open files per worker (raises the OS limit for nginx)

events {
    worker_connections 4096;      # max simultaneous connections PER worker
    multi_accept on;              # accept all pending connections at once
}
```
- Rough max clients = `worker_processes × worker_connections`.
  - As a reverse proxy each client uses **2** connections (client + backend) → divide by 2.
- Each connection is a file descriptor. If `worker_connections` > the open-files limit you get `Too many open files` in the error log. Check:
```bash
cat /proc/$(pgrep -f "nginx: worker" | head -1)/limits | grep "open files"
```
- `worker_processes` above the core count doesn't help — nginx is non-blocking, extra workers just compete for CPU.

## Keep-Alive (Client Side)
```nginx
keepalive_timeout 65s;           # how long an idle client connection stays open
keepalive_requests 1000;         # requests per connection before closing (default 1000)
```
- Keep-alive saves a TCP (+TLS) handshake per request. Too long a timeout with many idle clients just holds file descriptors — 15–65s is typical.

## Client Limits / Timeouts
```nginx
client_body_timeout   15s;       # between two reads of the request body
client_header_timeout 15s;       # whole header must arrive in this time
send_timeout          15s;       # between two writes to the client
client_max_body_size  10m;
```
- Shorter timeouts protect against **slowloris**-style attacks (clients holding connections open by sending very slowly).

## Open File Cache
```nginx
open_file_cache          max=10000 inactive=30s;
open_file_cache_valid    60s;
open_file_cache_min_uses 2;
open_file_cache_errors   on;
```
- Caches file descriptors, sizes, and "file not found" results → fewer `open()`/`stat()` syscalls for busy static sites.
- Downside: file changes on disk may take up to `open_file_cache_valid` to be noticed.

## Proxy Cache (Caching Backend Responses)
- Nginx can store backend responses on disk and serve them directly → the backend isn't touched for repeated requests.

### Step 1: define the cache zone (http context)
```nginx
proxy_cache_path /var/cache/nginx/app
                 levels=1:2              # 2-level dir structure (avoid millions of files in one dir)
                 keys_zone=app_cache:10m # 10 MB of keys in shared memory (~80k entries)
                 max_size=1g             # disk limit, LRU eviction
                 inactive=60m            # delete if not accessed for 60 min (even if still fresh)
                 use_temp_path=off;      # write directly into cache dir (avoid extra copy)
```

### Step 2: use it in a location
```nginx
location / {
    proxy_pass http://backend;
    proxy_cache app_cache;
    proxy_cache_valid 200 301 10m;       # cache these statuses for 10 minutes
    proxy_cache_valid 404 1m;
    proxy_cache_key $scheme$host$request_uri;   # default is $scheme$proxy_host$request_uri

    proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
    proxy_cache_background_update on;    # serve stale while refreshing in the background
    proxy_cache_lock on;                 # only ONE request goes to backend for a missing key

    add_header X-Cache-Status $upstream_cache_status;   # debug header
}
```

| `$upstream_cache_status` | Meaning |
|---|---|
| `MISS` | Not in cache, fetched from backend |
| `HIT` | Served from cache |
| `EXPIRED` | Was in cache but stale, re-fetched |
| `STALE` | Served stale (backend down or `updating`) |
| `UPDATING` | Served stale while another request updates it |
| `BYPASS` | Skipped because of `proxy_cache_bypass` |

```bash
curl -sI http://localhost/ | grep X-Cache-Status    # MISS first time
curl -sI http://localhost/ | grep X-Cache-Status    # then HIT
```

### What Nginx Will / Won't Cache
- Respects backend headers: `Cache-Control: private/no-store/no-cache`, `Set-Cookie`, and `Expires` → **not cached** (by default).
- Only `GET` and `HEAD` are cached by default.
- **Never cache personalized pages for everyone.** A logged-in user's page served from cache to another user is a data leak. Skip the cache when a session cookie is present:
```nginx
proxy_cache_bypass $cookie_sessionid $http_authorization;   # don't READ from cache
proxy_no_cache     $cookie_sessionid $http_authorization;   # don't WRITE to cache
```
  - Any non-empty, non-"0" value → bypass.

### Microcaching
- Cache dynamic pages for just **1 second**. Under a traffic spike, the backend serves at most ~1 request/second per URL, nginx serves the rest.
```nginx
proxy_cache_valid 200 1s;
proxy_cache_use_stale updating;
proxy_cache_lock on;
```

### Clearing the Cache
```bash
sudo rm -rf /var/cache/nginx/app/*      # open-source nginx has no purge API (Plus does)
```

## Measuring Performance
```bash
# Load test (install: apt install apache2-utils / wrk / hey)
ab -n 10000 -c 100 http://localhost/
wrk -t4 -c200 -d30s http://localhost/
hey -n 10000 -c 100 http://localhost/

# Request timing breakdown
curl -o /dev/null -s -w "dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n" https://example.com
```

### stub_status (Basic Metrics)
```nginx
server {
    listen 127.0.0.1:8081;
    location = /nginx_status {
        stub_status;
        allow 127.0.0.1;
        deny all;
    }
}
```
```bash
curl http://127.0.0.1:8081/nginx_status
# Active connections: 3
# server accepts handled requests
#  1050 1050 3021
# Reading: 0 Writing: 1 Waiting: 2
```
- `accepts` ≠ `handled` → connections dropped (usually `worker_connections` limit hit).
- Prometheus: `nginx-prometheus-exporter` scrapes this endpoint.

## Key Takeaways
| Concept | Summary |
|---|---|
| Workers | `worker_processes auto`, tune `worker_connections` + file limits |
| Timeouts | Short client timeouts resist slow clients |
| `open_file_cache` | Fewer syscalls for static sites |
| `proxy_cache_path` + `proxy_cache` | Cache backend responses on disk |
| `X-Cache-Status` | Debug HIT/MISS via `$upstream_cache_status` |
| Personalized content | `proxy_cache_bypass` / `proxy_no_cache` on session cookies |
| Microcaching | 1s cache absorbs traffic spikes |
| `stub_status` | Basic live connection metrics |
