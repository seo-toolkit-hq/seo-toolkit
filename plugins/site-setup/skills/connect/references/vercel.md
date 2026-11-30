# Vercel

Ask where the person changes routing, and recommend the first way.

## 1. A routing rule in Vercel's dashboard (recommended)

No code and no redeploy, and it works on the free plan. A dashboard rule runs before the site's own files.

1. In Vercel, open the project, then CDN → Routing Rules → Create Route. Skip the box that writes the rule for you: it writes `:path*`, which Vercel does not fill in.
2. Under If Request Path, choose **Regex** and paste `^{BASE}(/.*)?$`.
3. Under Then, choose **Rewrite** (not Redirect) and paste `{TARGET}$1`.
4. Name it, click Create Rule, then **Publish**. A rule marked Draft does nothing.

## 2. `vercel.json` with `rewrites`, or no `vercel.json` yet

Put these first in `rewrites`, and keep the site's own entries after them. A catch-all such as `/(.*)` → `/index.html` goes last.

```json
{
  "rewrites": [
    { "source": "{BASE}", "destination": "{TARGET}/" },
    { "source": "{BASE}/:path(.*)", "destination": "{TARGET}/:path" }
  ]
}
```

Merge them into the existing file; do not replace it. Deploy to **Production**: a Preview deployment does not serve the site's own address. Never write `{BASE}/:path*`: behind a catch-all it misses every address that ends in `/`.

A `vercel.json` rewrite runs after the site's own files, so a page the site already has at `{BASE}` wins over it. If that happens, use the dashboard rule instead.

## 3. `vercel.json` that already uses `routes`

Vercel ignores `rewrites` in a file that has `routes`, without an error. Add this as the first entry in `routes`, above `{ "handle": "filesystem" }`, then deploy to Production:

```json
{ "src": "^{BASE}(/.*)?$", "dest": "{TARGET}$1" },
```
