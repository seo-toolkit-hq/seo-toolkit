# Apache

Needs `mod_proxy`, `mod_proxy_http` and `mod_ssl`. Add this inside the site's `VirtualHost`:

```apache
SSLProxyEngine on
ProxyPassMatch "^{BASE}(/.*)?$" "{TARGET}$1"
```

- Leave `ProxyPreserveHost` off: the article server reads the Host header.
- Test and reload: `apachectl configtest && apachectl graceful`.

This block has not yet run on a live Apache site. If the check fails, its answer (who answered, and why) is the starting point.
