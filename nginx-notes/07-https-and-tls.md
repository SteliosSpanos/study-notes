# Section 7: HTTPS and TLS

## Why TLS Termination at Nginx
- Nginx handles the TLS handshake and encryption; backends receive plain HTTP over a private network/localhost.
- One place to manage certificates, protocols, and ciphers for every app.
- If backends are on **other machines** across an untrusted network, re-encrypt to them too (`proxy_pass https://...`).

## Basic HTTPS Server
```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;                                   # nginx 1.25.1+ syntax
    server_name example.com www.example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    root /var/www/example;
}
```
- `ssl_certificate` must be the **full chain** (your cert + intermediate certs). Using only the leaf cert works in some browsers but breaks `curl`, mobile apps, and other clients with "unable to get local issuer certificate".
- Older syntax `listen 443 ssl http2;` is deprecated — nginx -t warns. Use the separate `http2 on;` directive.
- Private key permissions: readable by root only (`600`). The master process (root) reads it before dropping privileges.

## Redirect HTTP → HTTPS
```nginx
server {
    listen 80;
    listen [::]:80;
    server_name example.com www.example.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;        # let Let's Encrypt HTTP-01 challenges through
    }

    location / {
        return 301 https://$host$request_uri;
    }
}
```

## Let's Encrypt with Certbot
- Free, automated, 90-day certificates.
```bash
sudo apt install certbot python3-certbot-nginx

# Get a cert AND let certbot edit the nginx config for you
sudo certbot --nginx -d example.com -d www.example.com

# Get a cert only, configure nginx yourself
sudo certbot certonly --webroot -w /var/www/certbot -d example.com

sudo certbot certificates              # list certs + expiry dates
sudo certbot renew --dry-run           # test renewal
systemctl list-timers | grep certbot   # auto-renew timer installed by the package
```
- Requirements: DNS for the domain points to this server, and port 80 is reachable from the internet (for HTTP-01).
- Wildcard certs (`*.example.com`) need the **DNS-01** challenge (a DNS plugin for your provider).
- Certbot reloads nginx after renewal via a deploy hook. If you manage it manually: `--deploy-hook "systemctl reload nginx"`.

## Recommended TLS Settings
Based on the Mozilla "intermediate" profile (`ssl-config.mozilla.org` generates up-to-date configs):
```nginx
http {
    ssl_protocols TLSv1.2 TLSv1.3;            # TLS 1.0/1.1 are broken and deprecated
    ssl_prefer_server_ciphers off;            # modern ciphers are all fine; let clients pick (mobile → ChaCha20)

    ssl_session_cache   shared:SSL:10m;       # ~40k sessions, shared across workers → fast resumptions
    ssl_session_timeout 1d;
    ssl_session_tickets off;                  # tickets weaken forward secrecy unless keys are rotated

    ssl_dhparam /etc/nginx/dhparam.pem;       # only needed if you allow DHE ciphers
}
```
- Put shared TLS settings at `http` level (or in a snippet) so every server gets them.
- **OCSP stapling** (`ssl_stapling on;`) used to be recommended. Let's Encrypt stopped running OCSP in 2025, so for LE certs it does nothing — only useful with CAs that still provide OCSP.

## HSTS (HTTP Strict Transport Security)
```nginx
add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;
```
- Tells browsers: "only ever use HTTPS for this domain for the next 2 years". Browsers then refuse plain HTTP and refuse to click through certificate warnings.
- **Careful:** once a browser has seen it, you can't go back to HTTP until `max-age` expires. Start with a small `max-age=300` and increase. `includeSubDomains` breaks any subdomain that isn't on HTTPS yet.
- `always` → also send on error responses (otherwise `add_header` only applies to 2xx/3xx).

## HTTP/2 and HTTP/3
- **HTTP/2**: multiplexes many requests over one TCP connection, header compression. Browsers only use it over TLS. Enable with `http2 on;`.
- **HTTP/3 (QUIC)**: runs over **UDP**, avoids TCP head-of-line blocking, faster on lossy/mobile networks. Requires nginx built with QUIC support (official packages 1.25+).
```nginx
server {
    listen 443 ssl;
    listen 443 quic reuseport;              # "reuseport" only on ONE server block per port
    http2 on;
    http3 on;
    add_header Alt-Svc 'h3=":443"; ma=86400';   # advertise HTTP/3 to browsers
    # ...certs...
}
```
- Open **UDP 443** in the firewall too.

## Multiple Sites, One IP (SNI)
- **SNI** (Server Name Indication): the client sends the hostname during the TLS handshake, so Nginx can pick the right certificate. Lets many HTTPS sites share one IP. Supported by every modern client.
```bash
nginx -V 2>&1 | grep -o "TLS SNI support enabled"
```

## Testing TLS
```bash
curl -vI https://example.com                     # handshake details + headers
openssl s_client -connect example.com:443 -servername example.com </dev/null
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -dates -issuer -subject  # expiry + issuer
curl -I --http2 https://example.com              # check HTTP/2 → "HTTP/2 200"
```
- Online: SSL Labs server test (`ssllabs.com/ssltest`) — aim for an A rating.

## Self-Signed Cert (Local Dev Only)
```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/dev.key -out /etc/nginx/ssl/dev.crt \
  -subj "/CN=localhost"
```
- Browsers will warn. For trusted local certs use `mkcert`.

## Key Takeaways
| Concept | Summary |
|---|---|
| `ssl_certificate` | Use the **fullchain** file |
| `http2 on;` | New syntax; `listen ... http2` is deprecated |
| Certbot | `certbot --nginx -d domain`, auto-renews via timer |
| Protocols | `TLSv1.2 TLSv1.3` only |
| HSTS | Powerful but sticky — ramp `max-age` up slowly |
| HTTP/3 | `listen 443 quic` + `http3 on` + open UDP 443 |
| Test | `openssl s_client`, `curl -v`, SSL Labs |
