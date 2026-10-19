# Section 10: Logging and Troubleshooting

## Access Log
```nginx
http {
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" "$http_user_agent"';

    # Extended format with timings: very useful for a reverse proxy
    log_format timed '$remote_addr [$time_local] "$request" $status $body_bytes_sent '
                     'rt=$request_time uct=$upstream_connect_time urt=$upstream_response_time '
                     'upstream=$upstream_addr cache=$upstream_cache_status';

    access_log /var/log/nginx/access.log main;
}

server {
    access_log /var/log/nginx/app.access.log timed;   # per-site log
    location = /health { access_log off; }            # silence health checks
}
```

### JSON Logs (for Loki, ELK, Datadog...)
```nginx
log_format json escape=json '{'
    '"time":"$time_iso8601",'
    '"remote_addr":"$remote_addr",'
    '"method":"$request_method",'
    '"uri":"$request_uri",'
    '"status":$status,'
    '"bytes":$body_bytes_sent,'
    '"request_time":$request_time,'
    '"upstream_time":"$upstream_response_time",'
    '"user_agent":"$http_user_agent"'
'}';
access_log /var/log/nginx/access.json json;
```

### Conditional Logging
```nginx
map $status $loggable {
    ~^[23]  0;       # skip 2xx/3xx
    default 1;
}
access_log /var/log/nginx/errors-only.log main if=$loggable;
```

## Error Log
```nginx
error_log /var/log/nginx/error.log warn;
```
| Level | Use |
|---|---|
| `debug` | Very verbose; needs nginx built `--with-debug` (`nginx -V`) |
| `info` / `notice` | Informational |
| `warn` | Something odd but not failing — good default |
| `error` | A request failed (default level) |
| `crit` / `alert` / `emerg` | Serious / nginx can't start |
- The error log is **the** place to look first. It says *why* (permission denied, connection refused, upstream timed out) where the access log only says *what* (status code).
- Debug just one client IP:
```nginx
events {
    debug_connection 203.0.113.42;
}
```

## Reading Logs
```bash
sudo tail -f /var/log/nginx/access.log /var/log/nginx/error.log
sudo journalctl -u nginx -e                    # startup failures (systemd)
docker logs -f nginx                           # Docker: logs go to stdout/stderr

# Top status codes
awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn

# Top client IPs
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head

# Top requested URLs that returned 404
awk '$9 == 404 {print $7}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head

# All 5xx in the last part of the log
tail -n 5000 /var/log/nginx/access.log | awk '$9 ~ /^5/'
```
- Field numbers assume the default `combined`/`main` format. (See Tools notes, Section 5 for more `awk`/`grep`.)
- Logrotate handles rotation: `/etc/logrotate.d/nginx`. After rotation nginx must reopen files: `nginx -s reopen` (the logrotate script does this).

## Status Codes Cheat Sheet
| Code | Meaning in nginx context | Typical cause | Look at |
|---|---|---|---|
| **400** | Bad Request | Malformed request, header too big, plain HTTP sent to HTTPS port | error log; `large_client_header_buffers` |
| **403** | Forbidden | File permissions, missing `x` on a parent dir, no index file + `autoindex off`, `deny` rule, SELinux | `namei -l path`, error log |
| **404** | Not Found | Wrong `root`/`alias`, wrong location matched | error log shows the full path it tried |
| **405** | Method Not Allowed | POST to a static file | route to backend |
| **413** | Entity Too Large | Upload > `client_max_body_size` (default 1m) | raise it |
| **429** | Too Many Requests | `limit_req`/`limit_conn` with `*_status 429` | rate limit zone |
| **444** | (nginx-only) Connection closed | `return 444` — catch-all server | intended |
| **499** | (nginx-only) Client Closed Request | Client gave up before response — usually backend too slow | `$request_time`, backend perf |
| **500** | Internal Server Error | Backend error, or nginx rewrite loop | backend logs, error log |
| **502** | Bad Gateway | Backend **down / refused / crashed / bad response** | is the app running? correct port? |
| **503** | Service Unavailable | All upstreams marked failed, or `limit_req` default status | upstream health |
| **504** | Gateway Timeout | Backend slower than `proxy_read_timeout` | backend perf, timeouts |

## Troubleshooting Playbooks

### Nginx won't start / reload
```bash
sudo nginx -t                         # shows file + line of the problem
sudo journalctl -u nginx -e --no-pager
```
| Error | Fix |
|---|---|
| `bind() to 0.0.0.0:80 failed (98: Address already in use)` | Something else on port 80: `sudo ss -tlnp 'sport = :80'` (Apache? another nginx? container?) |
| `host not found in upstream "app"` | Hostname not resolvable at startup — container not up, typo, or use `resolver` + variable |
| `unknown directive "..."` | Typo, or module not loaded/compiled (`nginx -V`) |
| `"..." directive is not allowed here` | Directive in the wrong context (check docs **Context:**) |
| `cannot load certificate` | Wrong path or permissions on cert/key |
| `could not build server_names_hash` | Long/many server names → `server_names_hash_bucket_size 64;` in http |

### 502 Bad Gateway
```bash
sudo tail -n 20 /var/log/nginx/error.log
# connect() failed (111: Connection refused) while connecting to upstream  → app not listening on that address/port
# upstream prematurely closed connection                                  → app crashed mid-request
# connect() to unix:/run/php/php-fpm.sock failed (13: Permission denied)  → socket permissions
# connect() to 127.0.0.1:3000 failed (13: Permission denied)              → SELinux blocks nginx outbound

curl -v http://127.0.0.1:3000/          # does the backend answer directly?
ss -tlnp | grep 3000                    # is it listening, and on which IP?
sudo setsebool -P httpd_can_network_connect 1    # RHEL/Fedora SELinux fix
```
- App listening on `127.0.0.1` inside a container is **not** reachable from the nginx container — the app must bind `0.0.0.0`.
- After `docker compose up` recreated the app container: nginx may hold the old IP → reload nginx or use runtime DNS (Section 5).

### 504 Gateway Timeout
- Error log: `upstream timed out (110: Connection timed out) while reading response header from upstream`.
- Find slow requests via `$upstream_response_time` in logs. Fix the backend first; raise `proxy_read_timeout` only for locations that are legitimately slow.

### 404 / wrong content served
```bash
sudo nginx -T | grep -nE "server_name|listen|root|alias|location"
curl -v -H "Host: example.com" http://127.0.0.1/path
```
- Wrong site answering → check `server_name`, `default_server`, and that the site is actually enabled (symlink in `sites-enabled`).
- Error log line `open() "/var/www/html/foo" failed (2: No such file or directory)` shows the **exact** path nginx built → compare with what you expected from `root`/`alias`.

### Redirect loop (ERR_TOO_MANY_REDIRECTS)
- Typical: TLS is terminated at a CDN/load balancer, which talks **HTTP** to nginx, and nginx redirects HTTP → HTTPS → forever.
- Fix: redirect based on the forwarded header, or redirect at the LB/CDN only:
```nginx
if ($http_x_forwarded_proto = "http") { return 301 https://$host$request_uri; }
```
- `curl -sIL http://example.com | grep -iE "^(HTTP|location)"` shows the chain.

### Config changes don't apply
- Forgot to reload; editing a file that isn't included (`nginx -T` shows what's loaded); browser cached a 301 (test with `curl` or a private window); CDN cache.

## Full Example: Docker Compose Stack
```
project/
├── docker-compose.yaml
├── nginx/
│   └── default.conf
├── app/        # backend on port 3000
└── dist/       # built frontend
```
```yaml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./dist:/usr/share/nginx/html:ro
    depends_on:
      - app
    restart: unless-stopped
  app:
    build: ./app
    restart: unless-stopped
```
```nginx
# nginx/default.conf
server {
    listen 80 default_server;
    server_name _;
    server_tokens off;
    client_max_body_size 10m;

    root /usr/share/nginx/html;
    index index.html;

    # Frontend SPA
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Long cache for hashed assets
    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Backend API
    location /api/ {
        proxy_pass http://app:3000;     # no URI → /api/... passed unchanged
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location = /health {
        access_log off;
        return 200 "ok\n";
    }
}
```
```bash
docker compose up -d
docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload     # after editing default.conf
docker compose logs -f nginx
```

## Key Takeaways
| Concept | Summary |
|---|---|
| Error log first | It explains the *why* behind a status code |
| Timing fields | `$request_time`, `$upstream_response_time` find slow backends |
| JSON logs | `escape=json` for log pipelines |
| 502 | Backend down/refused/permission — test backend with `curl` directly |
| 504 | Backend too slow for `proxy_read_timeout` |
| 403 | Permissions (`namei -l`), missing index, SELinux |
| `nginx -T` | Ground truth of what config is actually loaded |
