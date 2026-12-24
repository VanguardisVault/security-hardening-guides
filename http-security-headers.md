# HTTP Security Headers & Server Version Hardening Guide

**Prepared by Vanguardis Vault Security Research Team**

## Why This Matters
Missing HTTP security headers expose web applications to **Clickjacking (`X-Frame-Options`)**, **Cross-Site Scripting (`Content-Security-Policy`)**, **MIME-Sniffing**, and **TLS Downgrade attacks**, while exposing server software versions (`Server: nginx/1.18.0`) helps attackers target known CVEs.

---

## Option A: Nginx Hardening Snippet
Add inside your `server { ... }` block and reload Nginx (`sudo nginx -t && sudo systemctl reload nginx`):

```nginx
# Hide Nginx version number
server_tokens off;

# Prevent Clickjacking
add_header X-Frame-Options "SAMEORIGIN" always;

# Prevent MIME-type sniffing
add_header X-Content-Type-Options "nosniff" always;

# Enforce HTTPS (HSTS - 1 year)
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

# Control referrer information leakage
add_header Referrer-Policy "strict-origin-when-cross-origin" always;

# Restrict browser features
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
```

---

## Option B: Apache (`.htaccess`) Hardening Snippet
Add to your root `.htaccess` or VirtualHost config:

```apache
# Hide Apache version signature
ServerSignature Off
ServerTokens Prod

<IfModule mod_headers.c>
    Header always set X-Frame-Options "SAMEORIGIN"
    Header always set X-Content-Type-Options "nosniff"
    Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
    Header always set Referrer-Policy "strict-origin-when-cross-origin"
    Header always set Permissions-Policy "geolocation=(), microphone=(), camera=()"
</IfModule>
```

---

## Option C: Cloudflare Zero-Code Fix
If your domain uses **Cloudflare**:
1. Open **Cloudflare Dashboard -> Rules -> Transform Rules -> Modify Response Header**.
2. Select the built-in **"Add security headers"** managed template and click **Deploy**.
