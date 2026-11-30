# Cloudflare

Ask how Cloudflare serves the site. If it is not sure: in Cloudflare, open the domain → Workers Routes. A route such as `{domain}/*` pointing to a Worker means the site itself runs on Workers.

## 1. A server behind Cloudflare (most sites)

The site's DNS record must be **proxied** (orange cloud): Workers only run on proxied records.

1. Workers & Pages → Create application → Start with Hello World. Name it, for example `articles-proxy`, and click Deploy.
2. Click Edit code, replace everything with this, then Deploy:

```js
const BASE = "{BASE}";
const TARGET = "{TARGET}/";

export default {
  async fetch(request) {
    const url = new URL(request.url);
    if (url.pathname !== BASE && !url.pathname.startsWith(BASE + "/")) return fetch(request);
    const rest = url.pathname.slice(BASE.length).replace(/^\//, "");
    return fetch(TARGET + rest + url.search, {
      method: request.method,
      headers: new Headers(request.headers),
      body: request.body,
      redirect: "manual",
    });
  },
};
```

3. Open the domain → **Workers Routes** → Add route. Paste the route `{host}{BASE}*`, pick the Worker, and save. If visitors also use the address with or without `www.`, add that route to the same Worker too.

Use the domain's Workers Routes, not the Worker's own "Add Domain" button, which hands the whole site to the Worker. Never use `{host}/*` or `*{host}/*`: those take over every page of the site.

## 2. A site that runs on Workers (wrangler, Workers Builds)

A `_redirects` line cannot do this on Cloudflare: it refuses to send visitors to another site. The site's own Worker sends `{BASE}` to the articles and everything else to the site as before. In the file that `main` points to in the wrangler config:

```js
const BASE = "{BASE}";
const TARGET = "{TARGET}/";

export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    if (url.pathname === BASE || url.pathname.startsWith(BASE + "/")) {
      const rest = url.pathname.slice(BASE.length).replace(/^\//, "");
      return fetch(TARGET + rest + url.search, {
        method: request.method,
        headers: new Headers(request.headers),
        body: request.body,
        redirect: "manual",
      });
    }
    return env.ASSETS.fetch(request); // or the Worker's existing code
  },
};
```

In `wrangler.jsonc`, under `"assets"`, add these two and keep what is there. Without `run_worker_first`, browsers get the site's own page at `{BASE}`. If `assets` already has a binding, keep it and use its name instead of `ASSETS` in the code.

```json
"assets": {
  "binding": "ASSETS",
  "run_worker_first": ["{BASE}", "{BASE}/*"]
}
```

With `wrangler.toml`, the same two go under `[assets]`:

```toml
[assets]
binding = "ASSETS"
run_worker_first = ["{BASE}", "{BASE}/*"]
```

Deploy with `wrangler deploy`, or push if Workers Builds is connected. No route to add: the Worker already serves the whole site.

## A subdomain on Cloudflare DNS

Use `dns.md`, and set the record to **DNS only** (grey cloud).
