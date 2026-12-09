---
name: connect
description: Set up a site so its articles show under its own address, on a path such as {domain}/articles or on a subdomain such as articles.{domain}. Finds which host serves the site and says exactly where the rule goes on Vercel, Netlify, Cloudflare, AWS Amplify, Google Cloud, Railway, nginx, Apache or in DNS, then checks that it works. Use for "connect {domain}", "set up the articles path on my site", "where do I put the rewrite on Netlify", "add articles.{domain}".
---

# Connect a site

The articles live on a separate article server. One rule on the person's own host sends a path (`/articles`) or a subdomain (`articles.{domain}`) there, so visitors and search engines see the articles on the site's own address. This skill says where that rule goes. It never changes the person's host or DNS itself.

## 1. Find the connection

Call `site_connection(domain)`.

| It shows | Then |
|---|---|
| A connection with `platform` hosted | Go on. Its `site_url` is the address the articles will use |
| `platform` wordpress | Nothing to set up here: articles publish straight into the WordPress site. The `site-setup:wordpress` skill checks or changes that connection |
| `platform` php or other | This skill does not cover that site. The provider sets it up |
| No connection | A WordPress site: the `site-setup:wordpress` skill sets it up (admin accounts). Any other site: the set-up starts on the dashboard's publishing set-up page for this domain (choose another kind of website), or with the provider |

## 2. The two values every rule needs

- `{BASE}` is the path part of `site_url`, such as `/articles`, and `{host}` its host name (`{domain}` or `www.{domain}`). For a subdomain address there is no path: use the DNS recipe.
- `{TARGET}` is the article server address for this site, shown on the dashboard's publishing set-up page. The recipes write it without its final `/`. Every block on that page is already filled in, so the safest way is to copy the block from there. Never build `{TARGET}` from the domain name or guess it.

## 3. Find the host

Ask where the site is hosted. If the person does not know, the headers of their home page tell: `curl -sI https://{domain}/`.

| Header | Host |
|---|---|
| `x-vercel-id` | Vercel |
| `x-nf-request-id` | Netlify |
| `x-amz-cf-id` or `x-amzn-requestid` | AWS |
| `x-railway-request-id` or `server: railway` | Railway |
| `cf-ray` | Cloudflare is in front; the `server` header names what is behind it |
| `server: nginx` or `server: Apache` | Their own server, or Google Cloud Run with nginx |

A site builder such as Webflow, Framer, Wix or Lovable cannot route a path: behind Cloudflare's proxy it uses the Cloudflare recipe, otherwise a subdomain.

## 4. Give the recipe

Open the host's file in `references/` and walk the person through it:

| Host | File |
|---|---|
| Vercel | `references/vercel.md` |
| Netlify | `references/netlify.md` |
| Cloudflare (proxied DNS, or a site that runs on Workers) | `references/cloudflare.md` |
| AWS Amplify | `references/aws-amplify.md` |
| Google Cloud | `references/google-cloud.md` |
| Railway, or any Node server with Express | `references/railway.md` |
| nginx | `references/nginx.md` |
| Apache | `references/apache.md` |
| A subdomain, on any DNS provider | `references/dns.md` |

Two rules hold for every path recipe:
- **Order.** The rule goes above any catch-all that sends every path to the site's own page (`/* → /index.html`). Below it, the site answers with its own page.
- **Everything under the path.** The rule covers `{BASE}` itself and every address under it, images included.

A rewrite, never a redirect: a 301 or 302 sends visitors away from the site, and browsers remember a 301.

## 5. Check it

When the person says the change is live, call `hosted_check(domain)` and explain the answer with the site-setup check skill. A failed check right after a DNS change often only needs time.

## Never

- Change the host or DNS yourself, even when another tool could: hand the person the block.
- Ask for or handle passwords, API tokens or secret headers for the person's host.
- Tell the person to open the article server's status address in a browser: only the check can read it.
