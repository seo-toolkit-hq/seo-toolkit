# Railway, or any Node server with Express

Railway's edge cannot send a path to another server, so the route goes in the app's own Node server: Node 18 or later, Express 4 or 5, no new package. This block has not yet run on a live Railway site; it passed against the article server from a local Express app.

Add this right after `const app = express()`:

```js
// The articles: everything under {BASE} is passed on. Keep this above express.static and the SPA fallback.
const DROP_REQUEST = new Set(["host", "connection", "content-length", "accept-encoding"]);
const DROP_RESPONSE = new Set(["content-encoding", "content-length", "transfer-encoding", "connection"]);
app.use("{BASE}", async (req, res) => {
  try {
    const upstream = await fetch(`{TARGET}${req.url}`, {
      method: req.method,
      headers: Object.fromEntries(Object.entries(req.headers).filter(([name]) => !DROP_REQUEST.has(name))),
      body: ["GET", "HEAD"].includes(req.method) ? undefined : req,
      duplex: "half",
      redirect: "manual",
    });
    res.status(upstream.status);
    upstream.headers.forEach((value, name) => DROP_RESPONSE.has(name) || res.setHeader(name, value));
    res.end(Buffer.from(await upstream.arrayBuffer()));
  } catch {
    res.status(502).end();
  }
});
```

- Mount it **above** `express.static` and the fallback that sends `index.html` for every path. Below them, the app answers with its own page.
- `app.use("{BASE}", …)` covers `{BASE}`, `{BASE}/` and everything under it. Express takes `{BASE}` off `req.url`, so nothing else is needed.
- Keep the `try`/`catch`: if the article server cannot be reached, the route answers 502 and the rest of the app keeps serving.
- Redeploy the service. Railway redeploys on a push to the branch it watches.

Cannot change the app? Put Cloudflare in front and use `cloudflare.md`, or use a subdomain (`dns.md`).
