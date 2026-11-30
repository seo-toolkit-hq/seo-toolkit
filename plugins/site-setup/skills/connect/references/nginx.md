# nginx

Add these blocks inside the site's `server { … }` block, above `location /`:

```nginx
location {BASE}/ {
    proxy_pass {TARGET}/;
    proxy_ssl_server_name on;
}
location = {BASE} {
    proxy_pass {TARGET}/;
    proxy_ssl_server_name on;
}
```

- Keep nginx's default Host header: do not add a `proxy_set_header Host` line, because the article server reads it.
- Test and reload: `nginx -t && nginx -s reload`. On Google Cloud Run, redeploy instead (`google-cloud.md`).
