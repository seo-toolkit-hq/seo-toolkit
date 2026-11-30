# Google Cloud

Ask which Google Cloud service serves the site. If the person is not sure: Cloud Run → Domain mappings lists the domain when Cloud Run serves it; Network services → Load balancing shows a load balancer; Firebase → Hosting → Custom domains lists it for Firebase. App Engine and Google Sites cannot send a path to another server: use a subdomain (`dns.md`). A Compute Engine VM uses `nginx.md` or `apache.md`.

## Cloud Run with nginx (most sites)

1. Open Cloud Run → the service → Source, open the nginx config (`nginx.conf`, `default.conf` or a `.template`), then click Edit source.
2. Paste the blocks from `nginx.md` inside `server { … }`, above `location /`. Keep nginx's default Host header.
3. Click Save and redeploy, and wait for "Routing traffic: Completed".

No Source tab, or Edit source greyed out? The service is deployed from an image: put the same blocks in the repository's nginx config and deploy as usual. No nginx in the container? Use a subdomain, or for a Node app, the route in `railway.md`.

## A load balancer, or Firebase Hosting

Both need several steps (a backend for the article server and route rules on a load balancer; a small Cloud Run proxy for Firebase). The dashboard's publishing set-up page lists them filled in for the site; follow it there. These two ways have not yet been run on a live site, so check the result with the check skill straight away. A subdomain is the simpler choice on Firebase.
