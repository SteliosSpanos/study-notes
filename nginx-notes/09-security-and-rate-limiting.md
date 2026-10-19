# Section 9: Security and Rate Limiting

## Hide Version Info
```nginx
http {
    server_tokens off;      # "Server: nginx" instead of "Server: nginx/1.x.y" + version off error pages
}
```
- Doesn't fix vulnerabilities, but stops automated scanners from matching your exact version to known CVEs. **Keep nginx updated** — that's the real fix.

## Security Headers
```nginx
# snippets/security-headers.conf
add_header X-Content-Type-Options "nosniff" always;                    # no MIME sniffing
add_header X-Frame-Options "DENY" always;                              # no embedding in iframes (clickjacking)
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;   # HTTPS only
add_header Content-Security-Policy "default-src 'self'; frame-ancestors 'none'" always;
```
- **CSP** is the strongest XSS defense but most likely to break the site (inline scripts, CDNs, analytics). Roll out with `Content-Security-Policy-Report-Only` first.
- Remember the inheritance rule: any `add_header` in a `location` wipes these out there → `include` the snippet in that location too.
- Check: `curl -sI https://example.com` or `securityheaders.com`.

## Access Control by IP
```nginx
location /admin/ {
    allow 10.0.0.0/8;
    allow 203.0.113.42;
    deny  all;                # first match wins, top to bottom
}
```
- Behind a load balancer/CDN, `$remote_addr` is the LB's IP → configure `set_real_ip_from` (Section 5) first, or every request looks like it comes from the LB.

## HTTP Basic Auth
```bash
sudo apt install apache2-utils               # provides htpasswd
sudo htpasswd -c /etc/nginx/.htpasswd alice  # -c creates the file (only first time! it overwrites)
sudo htpasswd /etc/nginx/.htpasswd bob       # add another user
sudo chown root:www-data /etc/nginx/.htpasswd && sudo chmod 640 /etc/nginx/.htpasswd
```
```nginx
location /admin/ {
    auth_basic "Restricted";
    auth_basic_user_file /etc/nginx/.htpasswd;
}
```
- Credentials are only base64-encoded → **only use over HTTPS**.
- Keep `.htpasswd` **outside** the web root.
- Combine IP + password:
```nginx
location /admin/ {
    satisfy any;              # "any" = IP OR password; "all" = both required
    allow 10.0.0.0/8;
    deny  all;
    auth_basic "Restricted";
    auth_basic_user_file /etc/nginx/.htpasswd;
}
```
- For SSO/OAuth: `auth_request` sends a subrequest to an auth service (e.g. oauth2-proxy, Authelia) and allows the request only if it returns 2xx.

## Rate Limiting (limit_req)
- Uses the **leaky bucket** algorithm: requests drain at a fixed rate; excess requests wait in a queue (`burst`) or get rejected.

### Step 1: define a zone (http context)
```nginx
limit_req_zone $binary_remote_addr zone=per_ip:10m rate=10r/s;
limit_req_zone $binary_remote_addr zone=login:10m  rate=5r/m;
```
- `$binary_remote_addr` — client IP in compact binary form (smaller than `$remote_addr`) → 10 MB holds ~160k IPs.
- `rate=10r/s` — nginx actually enforces it as **1 request per 100ms**, not "10 any time within a second".

### Step 2: apply it
```nginx
limit_req_status 429;                 # default is 503, 429 Too Many Requests is more correct

location / {
    limit_req zone=per_ip burst=20 nodelay;
    proxy_pass http://backend;
}

location = /login {
    limit_req zone=login burst=3;
    proxy_pass http://backend;
}
```
| Setting | Behavior |
|---|---|
| no `burst` | Anything faster than the rate → rejected immediately |
| `burst=20` | Up to 20 extra requests are **queued** and released at the rate (adds delay) |
| `burst=20 nodelay` | 20 extra are served **immediately**, but queue slots refill only at the rate |
| `burst=20 delay=8` | First 8 extra served immediately, the rest delayed |

- `burst=N nodelay` is the usual choice for websites: allows normal page loads (many assets at once) but caps sustained abuse.
- Test the config without blocking anyone: `limit_req_dry_run on;` (logs what would be rejected).

## Connection Limiting (limit_conn)
```nginx
limit_conn_zone $binary_remote_addr zone=conn_per_ip:10m;

server {
    limit_conn conn_per_ip 20;        # max 20 simultaneous connections per IP
    limit_conn_status 429;

    location /downloads/ {
        limit_conn conn_per_ip 2;
        limit_rate 1m;                # 1 MB/s per connection
        limit_rate_after 10m;         # full speed for first 10 MB
    }
}
```

## Block Bad Requests
```nginx
# Only allow expected methods
if ($request_method !~ ^(GET|HEAD|POST|PUT|PATCH|DELETE|OPTIONS)$) {
    return 405;
}

# Block user agents via map
map $http_user_agent $blocked_agent {
    default         0;
    ~*(sqlmap|nikto|masscan)  1;
}
server {
    if ($blocked_agent) { return 403; }
}
```
- User-agent blocking is trivial to bypass — useful only against lazy scanners, not a real defense.
- For broader protection: **fail2ban** reading nginx logs, or a WAF (ModSecurity / Coraza, or a CDN WAF).

## Prevent Host Header Abuse
- Always have a catch-all `default_server` that returns `444` (Section 3). Otherwise random `Host:` values reach your app, which can enable cache poisoning or password-reset links pointing to attacker domains if the app trusts `Host`.

## Run with Least Privilege
- Workers run as an unprivileged `user` (`www-data`/`nginx`) — never `user root;`.
- Web root files owned by a deploy user, **readable** (not writable) by the nginx user.
- Docker: `nginxinc/nginx-unprivileged` image runs the master as non-root too (listens on 8080 instead of 80; see Docker notes, Section 11).

## Security Checklist
| Check | How |
|---|---|
| Version hidden | `server_tokens off;` |
| Up to date | Official nginx repo, regular updates |
| HTTPS only | HTTP → 301, HSTS, TLS 1.2+ |
| Security headers | Snippet included everywhere (watch `add_header` inheritance) |
| Catch-all server | `default_server` returning 444 |
| No dotfiles / backups served | `location ~ /\.(?!well-known) { deny all; }` |
| `alias` slashes consistent | No off-by-slash path traversal |
| Admin areas | IP allow-list and/or auth |
| Rate limits | `limit_req` on login/API endpoints |
| No autoindex | Unless intentional |
| Body size | `client_max_body_size` sized for real needs |

## Key Takeaways
| Concept | Summary |
|---|---|
| `server_tokens off` | Hide version (but still patch) |
| Headers | nosniff, frame options, HSTS, CSP (Report-Only first) |
| `allow`/`deny` | First match wins; fix real IP behind LBs |
| Basic auth | `htpasswd`, HTTPS only, file outside web root |
| `limit_req` | Leaky bucket; `burst` + `nodelay`; return 429 |
| `limit_conn` | Cap concurrent connections per key |
