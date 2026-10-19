# Section 3: Server Blocks and Locations

## Server Blocks (Virtual Hosts)
- One Nginx instance can host many sites. Each `server { }` block is a **virtual host**.
- Nginx picks a server block in two steps:
  1. **IP + port** — match `listen` against the address/port the connection arrived on.
  2. **Host header** — among those, match `server_name` against the request's `Host` header.
```nginx
server {
    listen 80;
    server_name example.com www.example.com;
    root /var/www/example;
}

server {
    listen 80;
    server_name blog.example.com;
    root /var/www/blog;
}
```

## listen
```nginx
listen 80;                        # all IPv4 addresses, port 80
listen [::]:80;                   # IPv6
listen 127.0.0.1:8080;            # only localhost
listen 443 ssl;                   # HTTPS (see Section 7)
listen 80 default_server;         # fallback for this ip:port
```

## server_name Matching Order
When several servers listen on the same ip:port, Nginx checks `server_name` in this order:
1. **Exact name** — `example.com`
2. **Longest wildcard starting with `*`** — `*.example.com`
3. **Longest wildcard ending with `*`** — `mail.*`
4. **First matching regex** (in order of appearance) — `~^(?<sub>.+)\.example\.com$`
5. Nothing matched → the **default server** for that ip:port.

- **Default server** = the one marked `default_server`, otherwise the **first** server block defined for that ip:port (file load order matters — this surprises people!).

### Catch-all / reject unknown hosts
- Requests that hit your IP directly or with a random `Host` should not land on your real site:
```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;            # "_" is just an invalid name, not special syntax
    return 444;               # nginx-specific: close connection, send nothing
}
```

## location Blocks
- Inside a server, `location` decides how a request URI is handled.

| Syntax | Type | Example |
|---|---|---|
| `location = /path` | Exact match | `location = /favicon.ico` |
| `location ^~ /path/` | Prefix, and **stop** (skip regex check) | `location ^~ /static/` |
| `location ~ regex` | Regex, **case-sensitive** | `location ~ \.php$` |
| `location ~* regex` | Regex, **case-insensitive** | `location ~* \.(jpg\|png\|gif)$` |
| `location /path/` | Plain prefix | `location /api/` |
| `location @name` | Named location (only for internal redirects) | `location @fallback` |

### Selection Algorithm (important!)
1. Check **exact** (`=`) matches. If found → use it, done.
2. Check all **prefix** locations, remember the **longest** match.
3. If that longest prefix has `^~` → use it, done.
4. Otherwise check **regex** locations **in the order they appear** in the file. **First** regex match wins.
5. No regex matched → use the remembered longest prefix.

```nginx
location = / { }                  # A: only exactly "/"
location / { }                    # B: everything (shortest prefix, fallback)
location /images/ { }             # C: prefix
location ^~ /static/ { }          # D: prefix, blocks regex
location ~* \.(jpg|png)$ { }      # E: regex
```
| Request | Winner | Why |
|---|---|---|
| `/` | A | Exact match |
| `/about` | B | Only prefix that matches |
| `/images/logo.png` | E | Prefix C remembered, but regex E matches and wins |
| `/static/logo.png` | D | `^~` stops regex checking |
| `/images/doc.pdf` | C | No regex matches → longest prefix |

- Order in the file does **not** matter for prefixes (longest wins), but **does** matter for regexes (first wins).

## root vs alias
- **`root`**: final path = `root` + **full URI**.
```nginx
location /images/ {
    root /data;
}
# /images/cat.png  →  /data/images/cat.png
```
- **`alias`**: final path = `alias` + URI **with the location prefix removed**.
```nginx
location /images/ {
    alias /data/pictures/;
}
# /images/cat.png  →  /data/pictures/cat.png
```
- Prefer `root` when possible. Use `alias` only when the URL and the folder name differ.

> **Security: the "off-by-slash" alias bug.** If the location has **no** trailing slash but the alias does:
> ```nginx
> location /img {            # missing trailing slash!
>     alias /data/images/;
> }
> ```
> then `/img../secret.txt` maps to `/data/images/../secret.txt` → **path traversal** outside the folder. Always keep slashes consistent: `location /img/ { alias /data/images/; }`.

## index and try_files
- `index` — file to serve when the URI is a directory.
```nginx
index index.html index.htm;
```
- `try_files` — try paths in order, fall back to the last argument (a URI, a named location, or `=code`).
```nginx
# Static site: file, then directory, then 404
location / {
    try_files $uri $uri/ =404;
}

# Single Page App (React, Vue...): unknown paths go to index.html (client-side routing)
location / {
    try_files $uri $uri/ /index.html;
}

# Serve static if exists, else send to the app
location / {
    try_files $uri @app;
}
location @app {
    proxy_pass http://127.0.0.1:3000;
}
```

## return and rewrite
- **`return`** — simplest and fastest. Stops processing and sends a status/redirect.
```nginx
return 301 https://$host$request_uri;      # permanent redirect
return 302 /maintenance.html;              # temporary redirect
return 403;
return 200 "OK\n";                         # plain text body (health check)
```
- **`rewrite regex replacement [flag];`** — change the URI with regex. Use only when `return` can't do it.
```nginx
rewrite ^/old-blog/(.*)$ /blog/$1 permanent;   # 301
rewrite ^/user/(\d+)$ /profile.php?id=$1 last;
```
| Flag | Effect |
|---|---|
| `last` | Stop rewrites, search for a new matching location with the new URI |
| `break` | Stop rewrites, stay in the current location |
| `redirect` | 302 to client |
| `permanent` | 301 to client |

### 301 vs 302 vs 307/308
| Code | Meaning | Note |
|---|---|---|
| 301 | Permanent | Browsers cache it hard; can change POST→GET |
| 302 | Temporary | Not cached; can change POST→GET |
| 307 | Temporary | Keeps method + body |
| 308 | Permanent | Keeps method + body |
- Test with 302 first, switch to 301 when sure — a wrong cached 301 is painful to undo for users.

## "If is Evil"
- `if` inside `location` behaves unexpectedly with many directives. Safe uses inside `location`: only `return` and `rewrite ... last`.
```nginx
# OK
if ($request_method = POST) { return 405; }
```
- For anything more complex, use `map`, `try_files`, or separate `location` blocks.

## Key Takeaways
| Concept | Summary |
|---|---|
| Server selection | ip:port first, then `server_name` |
| Default server | `default_server`, or the first one defined |
| Location order | `=` → longest prefix (`^~` stops) → first regex → longest prefix |
| root | path = root + full URI |
| alias | path = alias + URI minus location prefix; watch trailing slashes |
| try_files | Fallback chain; SPA pattern `try_files $uri $uri/ /index.html;` |
| return > rewrite | Use `return` for redirects whenever possible |
