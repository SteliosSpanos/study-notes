# Section 1: What is Nginx?

## Definition
- **Nginx** (pronounced "engine-x") is a high-performance **web server** that is also commonly used as a **reverse proxy**, **load balancer**, **HTTP cache**, and **TLS terminator**.
- Created by Igor Sysoev (first public release 2004) to solve the **C10K problem** — handling 10,000+ concurrent connections on a single machine.
- Open source (BSD-like license). There is also a commercial edition, **NGINX Plus**, with extra features (active health checks, API for live upstream changes, dashboard).

## Common Use Cases
| Role | What it does |
|---|---|
| Web server | Serves static files (HTML, CSS, JS, images) straight from disk, very fast |
| Reverse proxy | Sits in front of app servers (Node, Python, Go, PHP-FPM...) and forwards requests to them |
| Load balancer | Spreads traffic across several backend instances |
| TLS termination | Handles HTTPS so backends can speak plain HTTP internally |
| Cache | Stores backend responses and serves them without hitting the backend again |
| API gateway (light) | Routing by path, rate limiting, auth, header manipulation |

## Nginx vs Apache (Architecture)
- **Apache (prefork/worker MPM)**: traditionally **one process or thread per connection** → memory grows with concurrent connections; idle keep-alive connections are expensive.
- **Nginx**: **event-driven, asynchronous, non-blocking**. A small, fixed number of worker processes each handle **thousands** of connections using an event loop (`epoll` on Linux, `kqueue` on BSD/macOS).
- Result: Nginx keeps a low, predictable memory footprint under heavy load, especially with many slow or idle clients.
- Apache supports `.htaccess` (per-directory config changes without reload). Nginx has **no equivalent** — all config is central and needs a reload. This is faster (no per-request file lookups) but less flexible for shared hosting.

## Process Model
```
master process (runs as root)
 ├── worker process (runs as www-data / nginx)
 ├── worker process
 ├── cache manager / cache loader (only if caching is configured)
```
- **Master process**: reads and validates config, binds ports (needs root for ports < 1024), starts/stops workers. Does **not** handle requests.
- **Worker processes**: do all the actual work (accept connections, read requests, serve files, proxy). Run as an unprivileged user.
- Usually one worker per CPU core (`worker_processes auto;`).
```bash
ps -ef --forest | grep nginx
# root      1234     1  nginx: master process /usr/sbin/nginx
# www-data  1235  1234  nginx: worker process
# www-data  1236  1234  nginx: worker process
```

## Installing
```bash
# Debian / Ubuntu
sudo apt update && sudo apt install nginx

# RHEL / Fedora / Rocky
sudo dnf install nginx

# Start + enable at boot
sudo systemctl enable --now nginx
systemctl status nginx

curl -I http://localhost     # should return "HTTP/1.1 200 OK" and "Server: nginx"
```
- Distro packages can lag behind. For newer versions use the official repo at `nginx.org` (offers **stable** = even minor number, and **mainline** = odd minor number, which gets new features first and is what nginx itself recommends for most users).

### Running in Docker
```bash
docker run -d --name web -p 8080:80 nginx
docker run -d --name web -p 8080:80 -v "$PWD/site:/usr/share/nginx/html:ro" nginx:alpine
```
- Default web root inside the official image: `/usr/share/nginx/html`
- Default site config: `/etc/nginx/conf.d/default.conf`
- Logs go to stdout/stderr (`/var/log/nginx/access.log` is symlinked to `/dev/stdout`) → view with `docker logs web`.

## Important File Locations
| Path | Purpose |
|---|---|
| `/etc/nginx/nginx.conf` | Main config file (entry point) |
| `/etc/nginx/conf.d/*.conf` | Extra config files, auto-included (official packages, RHEL, Docker) |
| `/etc/nginx/sites-available/` | Debian/Ubuntu: all site configs |
| `/etc/nginx/sites-enabled/` | Debian/Ubuntu: symlinks to enabled sites (only these are loaded) |
| `/etc/nginx/mime.types` | File extension → `Content-Type` mapping |
| `/etc/nginx/snippets/` | Debian/Ubuntu: reusable config fragments |
| `/var/www/html` | Default web root (Debian/Ubuntu) |
| `/usr/share/nginx/html` | Default web root (RHEL, official packages, Docker) |
| `/var/log/nginx/access.log` | Every request |
| `/var/log/nginx/error.log` | Errors, warnings, startup problems |

### Debian-style sites-available / sites-enabled
```bash
sudo nano /etc/nginx/sites-available/myapp
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default     # disable the default welcome site
sudo nginx -t && sudo systemctl reload nginx
```

## Controlling Nginx
```bash
sudo nginx -t                   # TEST config syntax — always run before reload
sudo nginx -T                   # test + dump the FULL merged config (all includes)
sudo nginx -s reload            # graceful reload (same as systemctl reload nginx)
sudo nginx -s quit              # graceful shutdown (finish current requests)
sudo nginx -s stop              # fast shutdown
nginx -v                        # version
nginx -V                        # version + compile flags + built-in modules

sudo systemctl reload nginx     # preferred on systemd hosts
sudo systemctl restart nginx    # full stop/start (drops connections)
```
- **Reload is graceful**: master re-reads config, starts new workers with the new config, old workers finish their in-flight requests then exit → **zero downtime**.
- If the new config is invalid, the reload is rejected and the old workers keep running. Still, always `nginx -t` first.
- Habit: `sudo nginx -t && sudo systemctl reload nginx`

## Key Takeaways
| Concept | Summary |
|---|---|
| Event-driven | Few workers, thousands of connections each, low memory |
| Master vs workers | Master manages config/ports; workers serve requests |
| Main config | `/etc/nginx/nginx.conf`, which `include`s the rest |
| Test before reload | `nginx -t`, and `nginx -T` to see the full config |
| Reload, don't restart | `systemctl reload nginx` is zero-downtime |
