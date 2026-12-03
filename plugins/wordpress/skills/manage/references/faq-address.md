# FAQ address

The site's FAQ pages sit under one base: with the base `faq`, a question lives at `/faq/what-does-a-crown-cost/`. `seo-toolkit/faq-base` goes through the site's SEO Toolkit plugin. A site keeps the base its FAQ pages were first published under until someone moves it.

| Call | Body | Answer |
|---|---|---|
| `wordpress_get(domain, connection_id, "seo-toolkit/faq-base")` | | `{"slug": "questions", "managed": true, "free": ["faq"]}` |
| `wordpress_write(domain, connection_id, "PUT", "seo-toolkit/faq-base", "seo-toolkit/faq-base", body)` | `{"slug": "faq"}` | the same shape, after the move |

| Field | Holds |
|---|---|
| `slug` | the base now: one lowercase segment of letters, digits and hyphens, up to 64 characters |
| `free` | which of the suggested bases, `faq` and `questions`, nothing else on the site uses |
| `managed` | `false` when another plugin on the site registers the FAQ pages; their address then cannot be moved here |

## What a move does

- Every FAQ page gets its new address at once. Nothing else on the site moves.
- The old addresses forward to the new ones (a 301), so links in published articles and on other sites keep working. They are not rewritten.
- A page the site has exactly at the new base stays: it keeps showing at `/faq/`, and the FAQ pages sit under it.
- The addresses listed for the domain's FAQ pages are updated in the same call.
- Search engines keep the old addresses for a while and follow the forward. Search history for the FAQ pages splits at the move, which is why a base is moved once, on request, and not often.
- A cache plugin or CDN can serve an old page for a while. Check with `?v=` and a new number added to the address; if the old page persists, the site's cache needs clearing.
- To undo, send the base you read before the move. The addresses used in between then forward too.

## When the plugin refuses

Nothing is changed by a refused move.

| Status and code | Means, and next step |
|---|---|
| `400` `invalid_slug` | The base is not one lowercase segment of letters, digits and hyphens. Offer one that is |
| `409` `faq_base_taken` | Something else on the site already answers under that base, and the answer's `error` names it: another kind of content, a page that has pages under it, or a published post at that address. Leave it as it is, and offer another base from `free` or one the person names |
| `409` `faq_base_unmanaged` | Another plugin on the site registers the FAQ pages. The person asks their provider |
| `404` `rest_no_route` | The site's plugin is out of date. Update it under Plugins in the WordPress dashboard, or ask the provider |
