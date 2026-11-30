# AWS Amplify

1. In the AWS console, open the app in Amplify, then Hosting → Rewrites and redirects → Manage redirects.
2. Paste these two rules right after the opening `[`, above every rule already there. If the list was empty, delete the last comma. Amplify reads the list from the top.

```json
{ "source": "{BASE}/<*>", "status": "200", "target": "{TARGET}/<*>" },
{ "source": "{BASE}", "status": "200", "target": "{TARGET}/" },
```

3. Keep the status at 200: a 301 or 302 sends visitors to another address.
4. Save, then redeploy once (Deployments → Redeploy this version, or deploy any update), so Amplify drops any page it already served at `{BASE}`.

Moving rules later does not clear Amplify's cache: redeploy again after any change to them.
