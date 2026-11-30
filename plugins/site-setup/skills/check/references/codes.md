# Check codes and their fixes

`{BASE}` is the path the articles use, such as `/articles`; `{host}` the site's host name. When `answered_by` names a host, use that host's line; otherwise use the general fix.

## The rule on the site's host

| Code | Means | Fix |
|---|---|---|
| `not_deployed` | The host answered "not found" at `{BASE}`: the rule is not live yet, or its path is wrong | Save the rule, redeploy, and check it covers `{BASE}`. Vercel dashboard rule: the Rewrite address must end in `$1`, not `:path*`, and the rule must be Published. Vercel `vercel.json`: deploy to Production, not Preview |
| `catch_all_first` | The site's own page answered at `{BASE}`: the rule is missing, or a catch-all runs before it | Put the rule above the catch-all and redeploy. Vercel: a dashboard rule must be Published; `vercel.json` rewrites must come first, and a file with `routes` needs the routes version. Netlify: the line must be first in `_redirects`, and the top deploy must say Published. AWS Amplify: the two rules must sit at the top, then redeploy once. Express: mount the route above `express.static` |
| `slash_unrouted` | `{BASE}/` and other addresses ending in `/` still show the site's own page | Make the rule cover every address under `{BASE}`. Vercel `vercel.json`: the second rewrite must read `{BASE}/:path(.*)`, not `{BASE}/:path*` |
| `base_shadowed` | Addresses under `{BASE}` work but `{BASE}` itself does not, usually because the site has its own `{BASE}` page | Netlify: keep `200!` (or `force = true`). Vercel: use the dashboard rule, which runs before the site's files. Cloudflare: the route must be `{host}{BASE}*`, not `{host}{BASE}/*`. Or remove the site's own `{BASE}` page |
| `splat_missing` | Every address under `{BASE}` gets the same page: the rule drops the rest of the address | Netlify: the address must end in `/:splat`. Vercel: in `$1` (dashboard, routes) or `:path` (`vercel.json` rewrites) |
| `wrong_tenant` | The rule reaches the article server, but with the wrong site's address | Copy `{TARGET}` again exactly from the dashboard's set-up page. nginx and Google Cloud: remove any `proxy_set_header Host` line. If the site was connected in the last minute, check again first |
| `bad_redirect` | `{BASE}` redirects to another address, or loops | Make the rule a rewrite with status 200, not a redirect. If the whole site moved (for example to `www.`), the set-up needs the new address: ask the provider |
| `http_status` | The host answered with an error page | Check the host's logs, and any firewall or bot rule. nginx and Apache: `proxy_ssl_server_name on` or `SSLProxyEngine on` must be there |
| `route_too_broad` | The rule covers the whole site, so the home page now shows article pages. **Urgent** | Limit the rule to `{BASE}` right away. Cloudflare: the route must be `{host}{BASE}*` |
| `site_broken` | The site's own pages fail outside `{BASE}` | If it started with this set-up, the rule catches too much: on Cloudflare, remove routes ending in `/*`; in a site that runs on Workers, everything outside `{BASE}` must still reach the site's own code |
| `navigation_shadowed` | Browsers still get the site's own page at `{BASE}`, though the check reaches the articles | The rule must run before the site's files. A site on Workers: add `run_worker_first` |
| `cached_copy` | A cached copy answered | Exclude `{BASE}/.hr/` from caching in the CDN, purge it, and check again |

## Cloudflare

| Code | Means | Fix |
|---|---|---|
| `cf_no_route` | Cloudflare answered with the site's own page: no Worker route matched | Add the route `{host}{BASE}*` for the Worker in the domain's Workers Routes |
| `not_proxied` | The address did not go through Cloudflare | Turn the proxy on (orange cloud) for the site's record. Right after the change, wait a few minutes |
| `cf_challenge` | Cloudflare showed a bot check to the check | In Cloudflare → Security, turn off Bot Fight Mode, or the rule that challenges visitors at `{BASE}` |
| `cf_flexible_loop` | The address keeps redirecting to itself | Path: Cloudflare's SSL/TLS mode is Flexible; turn off the server's own redirect to https, or give the server a certificate and set SSL/TLS to Full (strict). Subdomain: set its record to DNS only |

## DNS and the connection

| Code | Means | Fix |
|---|---|---|
| `unreachable_dns` | The address is not in DNS | Add the record. If it was just added, wait and check again |
| `unreachable_tls` | The secure connection failed | Subdomain: keep the record DNS only and allow `letsencrypt.org` in any CAA records, then check again in a few minutes. Path: the site's own certificate is broken or expired; the host must renew it |
| `unreachable_connect` | Nothing answered on port 443 | Check the DNS records and that the site is up |
| `unreachable_timeout` | No answer within 15 seconds | Check again. If it lasts, remove DNS records that point to servers that are gone |
| `not_public` | The address is plain http or private | Fix the DNS record; the address must be public https |
| `wrong_target` | The subdomain points somewhere else | Make it the CNAME from the dashboard's set-up page, DNS only, with no A or AAAA record beside it |
| `origin_secret_missing` | The article server expects a header the set-up does not send | Ask the provider |
| `renderer_down` | The article server did not answer | On the article server's side; nothing to change. Try again later |

## Warnings on a passing check

| Code | Means | Fix |
|---|---|---|
| `subdomain_proxied` | The subdomain works, through Cloudflare's proxy, which can stop the certificate renewing | Set the subdomain's record to DNS only (grey cloud) |
| `cdn_stale` | The rule works, but a cache still shows the old `{BASE}` page to some visitors | Redeploy once, or purge the CDN cache |
| `footer_snippet_missing` | The articles work, but the home page does not load the footer script | Paste the footer snippet from the dashboard's set-up page once, before the closing body tag |
