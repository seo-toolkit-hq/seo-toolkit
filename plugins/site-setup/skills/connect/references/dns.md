# A subdomain (any DNS provider)

For an address such as `articles.{domain}`. Add one record where the domain's DNS is managed:

| Type | Name | Value |
|---|---|---|
| CNAME | the subdomain's label, such as `articles` | the host name shown for this record on the dashboard's publishing set-up page |

- On Cloudflare, set the record to **DNS only** (grey cloud). Through Cloudflare's proxy, the certificate cannot be issued or renewed.
- Remove any A or AAAA record on the same name.
- If the domain has CAA records, one must allow `letsencrypt.org` (`0 issue "letsencrypt.org"`). With no CAA records, nothing is needed.

The first check after the record resolves also requests the certificate. A failed check right after the change usually means waiting for the record to spread (up to an hour), not undoing it.
