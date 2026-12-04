---
name: clear-cache
description: Clear the page caches of a WordPress site the signed-in account may manage, through the site's own cache plugins (LiteSpeed, WP Rocket, W3 Total Cache, WP Super Cache, Breeze, Cache Enabler, WP Fastest Cache, SiteGround Optimizer, Autoptimize) - one page after a change, or the whole site after a site-wide change - then check the page as a visitor gets it, and say which cache still holds the old page when the site cannot reach it. Every clear is shown to the person and sent only after their yes. Use for "clear the cache on {domain}", "my change isn't showing on {domain}", "purge the about page", "the site still shows the old title", "which cache plugin does {domain} run".
---

# Clearing page caches

Load the `manage` skill first. It finds the site's connection, and its write steps apply here: show the change, wait for a clear yes, send once, check.

The site's SEO Toolkit plugin answers `seo-toolkit/cache`. It calls each cache plugin's own hook or function and never deletes files itself.

## When to clear

Clear only when one of these is true:

- A change was made and the page, as a visitor gets it, still shows the old version.
- The person says a change is not showing.
- A change that reaches every page was just made (theme, site-wide CSS, an SEO setting): one whole-site clear.

A clear with no changed page behind it does nothing useful and leaves every visitor a slower first load.

**Inside an assistant audit job.** In a claimed assistant audit job at its Fixes stage, the approved plan is your yes for a chosen item, and a clear its changes need is part of making them: a whole-site clear after its last settings change, or a page that still shows its old version. Tell the person, then send it with `job_id` (the job's id) and no `job_item_id`: a cache clear is the one change a job's write may make without an item. The `seo-audit` skill says the rest.

## Steps

1. **Check the page first.** Open its address as it is, and again with `?v=` and a new number (fetch it, or ask the person to open both). New with `?v=` but old without: a cache holds the old page. Old in both: the change itself did not take, so go back to `manage` and read the item.
2. **Read the layers:** `wordpress_get(domain, connection_id, "seo-toolkit/cache")` answers `layers` (the cache plugins found), `clear_all_wait_seconds` and `not_cleared`. An empty `layers` means no cache plugin the route knows: go to step 6.
3. **Choose the smallest scope:**
   - one post or page: `{"scope": "post", "id": 412}`. Find the id with `wordpress_get(domain, connection_id, "pages", {"search": "about", "_fields": "id,link"})`, or `posts`;
   - another address on the site, such as a home page that lists posts, the blog page or a category: `{"scope": "url", "url": "https://{domain}/blog/"}`;
   - the whole site, `{"scope": "all"}`: only after a change that reaches every page, at most once every 10 minutes.
4. **Show it and wait for a yes:** the site, the scope, the layers that will clear, the ones that will answer `skipped` (Breeze cannot clear one address; Autoptimize keeps CSS and JS, not pages, and clears only with `all`), and what no plugin reaches (`not_cleared`).
5. **Send it once:** `wordpress_write(domain, connection_id, "POST", "seo-toolkit/cache", "seo-toolkit/cache", {"scope": "post", "id": 412})`. Report each layer's `result`. WP Fastest Cache and Breeze also clear the post's archives and the home page; that is their own choice, not a whole-site clear.
6. **Check the page again**, without `?v=`. New: done. Still old: a cache the site cannot reach holds it.

   | What the person sees or knows | Likely cache | What they can do |
   |---|---|---|
   | The site uses Cloudflare | Cloudflare | Purge the address in Cloudflare, or install Cloudflare's WordPress plugin |
   | The site uses the Sucuri firewall | Sucuri | Clear the cache in the Sucuri dashboard |
   | A managed host (Kinsta, WP Engine, Flywheel, SiteGround and others) | The host's page cache | Purge it in the host's panel |
   | Only their own browser shows the old page | The browser | Reload without the cache, or open the page in a private window |

## When the site refuses

| The answer says | Next step |
|---|---|
| `clear_all_too_soon` (status 429) | The whole site was cleared less than 10 minutes ago. Clear the one page instead, or wait the seconds the message names |
| `invalid_url` | The url must be a full address on this site |
| `post_not_found` | No post has that id: look it up again |
| The site's SEO plugin is too old for that | Update SEO Toolkit for WordPress under Plugins in the WordPress dashboard, or ask the provider |

Other answers are in `manage`.

## Never

- Clear the whole site for a one-page change.
- Clear again to "make sure". One clear per change: if the page is still old, the cache is one the site cannot reach.
- Clear with no changed page behind it.
