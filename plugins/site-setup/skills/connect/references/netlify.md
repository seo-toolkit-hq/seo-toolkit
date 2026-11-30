# Netlify

Netlify has no rule editor in its dashboard, so the rule is a file in the deploy. Recommend the first way.

## 1. A `_redirects` file (recommended)

Netlify reads it before `netlify.toml`. It is one line, and it works with drag-and-drop deploys.

Open `_redirects` in the folder Netlify publishes, or create it. With Vite, Create React App or Astro that is `public/_redirects`; for a plain HTML site it sits next to `index.html`. Paste this as the **first line**:

```
{BASE}/*  {TARGET}/:splat  200!
```

- `{BASE}/*` also matches `{BASE}` itself, so one line is enough.
- Keep `200!`. Without the `!`, a page the site already has at `{BASE}` wins. A 301 or 302 sends visitors away.
- Without `/:splat`, every address gets the same page.

## 2. `netlify.toml`

First look for a `_redirects` file with a `/*` line: Netlify reads it first, and its catch-all wins over anything in `netlify.toml`. In that case use way 1. Otherwise paste this above any `from = "/*"` rule:

```toml
[[redirects]]
  from = "{BASE}/*"
  to = "{TARGET}/:splat"
  status = 200
  force = true
```

Keep `force = true`: without it, an existing `{BASE}` page on the site wins.

## For both

Deploy, then open Netlify → Deploys. The top deploy must say **Published**. If it shows a lock, auto publishing is off: click Publish deploy, or the old deploy keeps serving.
