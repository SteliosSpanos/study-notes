# Section 4: Serving Static Content

## Basic Static Site
```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/example;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```
```bash
sudo mkdir -p /var/www/example
echo "<h1>Hello from nginx</h1>" | sudo tee /var/www/example/index.html
sudo nginx -t && sudo systemctl reload nginx
curl -H "Host: example.com" http://localhost
```
- `curl -H "Host: ..."` lets you test a virtual host before DNS points to the server. Alternative: add `127.0.0.1 example.com` to `/etc/hosts`.

## File Permissions
- Workers run as `www-data` (Debian) or `nginx` (RHEL/Docker). They need:
  - **read** on files
  - **execute (x)** on **every directory** in the path (to traverse it)
```bash
sudo chown -R $USER:www-data /var/www/example
sudo find /var/www/example -type d -exec chmod 755 {} \;
sudo find /var/www/example -type f -exec chmod 644 {} \;

namei -l /var/www/example/index.html    # show permissions of every path component
```
- Serving from `/home/user/site` often fails with **403** because `/home/user` is `750`/`700`.
- On RHEL/Fedora, **SELinux** can block reads even with correct permissions:
```bash
sudo chcon -R -t httpd_sys_content_t /srv/site     # temporary label
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/site(/.*)?" && sudo restorecon -Rv /srv/site   # persistent
```

## MIME Types
- Nginx sets `Content-Type` from the file extension using `mime.types`.
```nginx
http {
    include       mime.types;
    default_type  application/octet-stream;   # unknown extension → browser downloads it
}
```
- CSS loaded as `text/plain` (styles not applying) → `include mime.types;` is missing or overridden.
- Add custom types:
```nginx
types {
    application/manifest+json webmanifest;
}
```
  - Careful: a `types { }` block inside a server/location **replaces** the inherited map there, it doesn't extend it. Add to `mime.types` or put it next to the include at http level.

## Efficient File Delivery
```nginx
http {
    sendfile on;           # kernel copies file → socket directly (no userspace copy)
    tcp_nopush on;         # with sendfile: send headers + start of file in one packet
    tcp_nodelay on;        # don't delay small packets (good for keep-alive)
}
```

## Compression (gzip)
```nginx
http {
    gzip on;
    gzip_comp_level 5;                 # 1-9; 4-6 is the sweet spot of CPU vs size
    gzip_min_length 256;               # don't bother compressing tiny responses
    gzip_vary on;                      # add "Vary: Accept-Encoding" for caches/CDNs
    gzip_proxied any;                  # also compress responses to proxied requests
    gzip_types
        text/plain text/css text/javascript application/javascript
        application/json application/xml image/svg+xml;
}
```
- `text/html` is **always** compressed when gzip is on — listing it in `gzip_types` triggers a "duplicate MIME type" warning.
- **Don't** gzip images (jpg/png/webp), video, zip — already compressed, just wastes CPU.
- Pre-compressed files: `gzip_static on;` serves `app.js.gz` if it exists next to `app.js` (build tools can generate these).
- Brotli is better than gzip but needs a third-party module (`ngx_brotli`), not in the default build.
```bash
curl -H "Accept-Encoding: gzip" -I http://localhost/app.js   # look for "Content-Encoding: gzip"
```

## Browser Caching Headers
```nginx
# Fingerprinted assets (app.3f9a1c.js) never change → cache forever
location ~* \.(?:css|js|woff2?|svg|png|jpg|jpeg|gif|webp|ico)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
    access_log off;                 # less log noise
}

# HTML should always be revalidated so users get new deploys
location ~* \.html$ {
    expires -1;                     # Cache-Control: no-cache
}
```
- `expires 30d;` sets both `Expires` and `Cache-Control: max-age=...`.
- Nginx sends `ETag` and `Last-Modified` automatically for static files → browser revalidates and gets a cheap **304 Not Modified**.

## Directory Listing
```nginx
location /files/ {
    autoindex on;                 # list directory contents when no index file
    autoindex_exact_size off;     # human-readable sizes
    autoindex_localtime on;
}
```
- Off by default. Only enable on purpose — easy way to leak files.

## Custom Error Pages
```nginx
error_page 404 /404.html;
error_page 500 502 503 504 /50x.html;

location = /404.html {
    root /var/www/errors;
    internal;                     # cannot be requested directly by clients
}
location = /50x.html {
    root /var/www/errors;
    internal;
}
```

## Hide Sensitive Files
```nginx
# Block dotfiles (.git, .env, .htpasswd) but allow Let's Encrypt challenges
location ~ /\.(?!well-known) {
    deny all;
}

# Block backup/source files
location ~* \.(bak|old|swp|sql|log)$ {
    deny all;
}
```
- A leaked `.git/` or `.env` in the web root is one of the most common real-world breaches. Better still: **don't deploy** them into the web root at all.

## Serving Static Files with Docker
```dockerfile
FROM nginx:alpine
COPY ./dist /usr/share/nginx/html
COPY ./nginx.conf /etc/nginx/conf.d/default.conf
```
```bash
docker build -t my-site .
docker run -d -p 8080:80 my-site
```
- Combined with a multi-stage build (build the app with Node, copy only `dist/` into `nginx:alpine`) this gives a tiny production image.

## Key Takeaways
| Concept | Summary |
|---|---|
| Permissions | Worker user needs read on files + execute on every parent dir |
| `mime.types` | Wrong/missing Content-Type → include it at http level |
| `sendfile` | Zero-copy file serving |
| gzip | Compress text types only; comp level ~5 |
| Caching | Long `expires` for fingerprinted assets, `no-cache` for HTML |
| `internal` | Location only reachable via internal redirects |
| Dotfiles | `deny all` for `/\.` except `.well-known` |
