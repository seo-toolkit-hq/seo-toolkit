# Blog address

The articles published through SEO Toolkit can sit under one base: with the base `blog`, an article lives at `/blog/caring-for-a-new-crown/`. `seo-toolkit/blog-base` goes through the site's SEO Toolkit plugin, version 0.21.0 or later. The base is off until someone sets it; the articles then live wherever the site's permalink setting puts its posts. Posts the site owner wrote never move.

| Call | Body | Answer |
|---|---|---|
| `wordpress_get(domain, connection_id, "seo-toolkit/blog-base")` | | `{"slug": "", "posts": 42, "index": null}` |
| `wordpress_write(domain, connection_id, "PUT", "seo-toolkit/blog-base", "seo-toolkit/blog-base", body)` | `{"slug": "blog"}`, or `{"slug": ""}` to turn it off | the same shape, after the move |

| Field | Holds |
|---|---|
| `slug` | the base now: one lowercase segment of letters, digits and hyphens, or `""` when off |
| `posts` | how many published articles sit under the base, or would move there |
| `index` | the address of the published page at the base, which can list the articles, or null when there is none |

## What a move does

- Every published article gets its new address at once, and one published later goes straight under the base. The site owner's own posts and pages stay where they are.
- The old addresses forward to the new ones (a 301), with any query string kept, so links in other pages and on other sites keep working.
- A page the site has exactly at the base stays, with its later pages and feeds: it keeps showing at `/blog/`, and the articles sit under it. Anything the site owner adds under the base later (a page, a category, another kind of content) keeps working too, unless it takes the exact name of an article. When there is none, the dashboard's Blog archive switch publishes a page that lists them at `/blog/`; for another base, change that page's slug to it.
- The article addresses listed for the domain, and the links between the articles, are updated on their own shortly after the move. If an article still shows its old address a few minutes later, send the same base again: it changes nothing on the site and retries that update.
- An article renamed after the move forwards its old name under the base to its new one.
- Yoast SEO rebuilds each article's canonical and `og:url` from the new address, without asking the site owner to run its data optimization. Another SEO plugin (WPSSO, for one) can keep the old one in its own cache: if the new page still shows the old address there, clear that plugin's cache in the WordPress dashboard.
- Search engines keep the old addresses for a while and follow the forward. Search history for the articles splits at the move, which is why the base moves once, on request, and not often.
- A cache plugin or CDN can serve an old page for a while, so clear the whole site's cache once after the move.
- To find an article to check, take the `address` of the first published item in `articles(domain)` before the move. After the move the same list shows its new address.
- Sending the base the site already has changes nothing.
- To undo, send the base you read before the move, `""` if it was off. The addresses under the base then forward back too.

## When the plugin refuses

Nothing is changed by a refused move.

| Status and code | Means, and next step |
|---|---|
| `400` `invalid_slug` | The base is not one lowercase segment of letters, digits and hyphens, nor `""`. Offer one that is |
| `409` `blog_base_multilingual` | Polylang, WPML, TranslatePress or Weglot shows the site in several languages, and the base does not work with their language addresses yet. The base stays off; turning it off is always accepted |
| `409` `blog_base_plain_permalinks` | The site's permalink setting is Plain, or puts `/index.php/` in every address, so posts have no address a base can go in front of. The permalink setting is not changed from here: the base stays off |
| `409` `blog_base_in_structure` | The permalink setting already starts every post's address with that base. Nothing moves |
| `409` `blog_base_taken` | Something else on the site already answers under that base, and the answer's `error` names it: a page there that has pages under it, another kind of content, a post that is not a page at that address, the FAQ or Resources pages, an address starting with `wp-`, another site of the same WordPress network at that address, or, when post addresses start with their category, a top-level category of that name. Leave it as it is, and offer another base or one the person names |
| The site's SEO plugin is too old for that | The site's SEO Toolkit plugin is older than 0.21.0. Update SEO Toolkit for WordPress under Plugins in the WordPress dashboard, or ask the provider |
