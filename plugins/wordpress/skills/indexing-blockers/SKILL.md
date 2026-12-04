---
name: indexing-blockers
description: Find what keeps a WordPress site the signed-in account may manage, or one of its pages, out of Google, and whose code does it - WordPress's "discourage search engines" setting, the SEO plugin's noindex choices, a theme or plugin adding noindex or an X-Robots-Tag header, robots.txt, a maintenance page, a security plugin or firewall - from the site's own diagnostics, the page as a visitor gets it, and Search Console. Reads only; any fix is a separate change shown to the person and sent only after their yes. Use for "is something blocking {domain} from Google", "why is {page} not indexed", "is a plugin noindexing my site", "my site disappeared from search", "check {domain} for noindex".
---

# Finding indexing blockers

This skill reads and reports. It changes nothing on the site.

Three views, each blind where another sees:

| View | Sees | Blind to |
|---|---|---|
| The site's diagnostics: `seo-toolkit/indexing-diagnostics` | WordPress's own setting, the SEO plugin's choices, which plugin, theme or WordPress itself added each tag or header | anything in front of WordPress: the host's firewall, Cloudflare |
| The page as a visitor gets it | status, robots tags, canonical, a challenge or block page | who put a tag there; what Google's crawler gets |
| Search Console | what Google fetched and indexed | why |

## Steps

1. **Find the site.** Load the `manage` skill for the domain's `connection_id`. The diagnostics need the site's
   highest access level: `wordpress_routes(domain, connection_id)` must list `plugins_and_themes`. If it does not,
   go on with steps 3 and 5 only and say the site's own view is missing.
2. **Read the diagnostics**, once per page in question, up to 10:

   ```
   wordpress_get(domain, connection_id, "seo-toolkit/indexing-diagnostics", {"url": "/services/"})
   ```

   With no `url` it checks the home page. Each answer also carries the site facts and robots.txt. The site fetches
   the page from its own server and records whose code did what (fields below).
3. **The visitor's view.** If you can fetch web pages, fetch each page once, as it is: note the status, any
   `<meta name="robots">` tag, the canonical, and whether it is the site's page or a challenge, "access denied" or
   maintenance page. Fetch politely, one page at a time; some hosts refuse everything after a burst. Without a web
   tool, ask the person to open the page in a private window and say what they see. Do not send a request that claims
   to be Google's crawler.
4. **Sort each page** with the verdict test below.
5. **Report** one line per page: the verdict, its confidence, the evidence, and where it came from. Then say what to
   change and who changes it, and ask for the Search Console check where the verdict says so.

## Reading the diagnostics

- `site.search_engines_discouraged: true` hides every page from search. It wins over everything else; with Rank
  Math or All in One SEO the SEO plugin prints that tag, but the setting is the cause.
- `site.maintenance_file: true`: WordPress is in the middle of an update and answers every page with an error.
- `site.seo_plugin.noindex` lists the post types and archives the SEO plugin hides from search.
  `page.seo_plugin.stored` `noindex` is set on the page itself; `default` follows that list.
- In `trace`, each owner is `plugin:{folder}`, `theme:{folder}`, `mu-plugin:{file}`, `core` (WordPress itself) or
  `unknown`.
  - Who hides a page: the owner of the `wp_robots` change whose `added` holds `noindex`. WordPress itself prints that
    tag, so `printed` shows `core`. Rank Math and All in One SEO print their own tag: read `printed`.
  - `headers`: each `X-Robots-Tag` header the site sent and who sent it. `unknown` means it was sent before the
    site's plugins finished loading or from code the diagnostics do not follow.
  - `ended_in` not empty: the request ended inside that plugin's code. A maintenance or coming-soon plugin, a
    redirect or a security block; `page.status` says which.
- `trace: null` with a `status`: the request never reached WordPress. A page cache, a firewall or the host answered.
  `error` instead of `status`: the site cannot reach itself (some hosts block that); rely on the visitor's view.
- An `X-Robots-Tag: noindex` on robots.txt itself, which Yoast sends, keeps robots.txt out of results, not the
  pages. Not a finding.
- `site.plugins_to_check`: security plugins may block or challenge crawlers; maintenance plugins replace pages.
  Name them when the visitor's view shows a block.

## The verdict test

For each page, the first row that holds:

| # | Evidence | Verdict |
|---|---|---|
| 1 | The visitor gets a challenge, block or maintenance page, or a 401, 403, 429 or 503 (the site's own `page.status` counts too) | Blocked for everyone. If `ended_in` or `plugins_to_check` names a plugin, that plugin; otherwise the host or a firewall in front of the site. A person must fix it |
| 2 | A noindex tag or header, and the diagnostics name its source | Blocked by that plugin, theme or setting. Name the setting to change |
| 3 | A noindex tag or header the diagnostics cannot see or call `unknown` | Blocked. The source is in front of WordPress (web server, host, CDN) or unknown |
| 4 | robots.txt disallows the page for Google (a `robots_txt` change added a `Disallow` that covers it, or `robots_txt.file` is true and the file does) | Blocked by robots.txt. Say whether it is a file on the server or written by a plugin |
| 5 | The canonical points to another address | Not blocked. Google is told to index the other address |
| 6 | None of these, but the person says Google cannot reach the site | Unproven. Ask for the Search Console check |
| 7 | None of these | No blocker found |

Each verdict carries a confidence:

| Confidence | When |
|---|---|
| Confirmed | Seen by the visitor and named by the diagnostics |
| Likely | Seen in one view only |
| Unproven | Needs Search Console |

A security tool that reports "Googlebot is blocked" from a test that only pretends to be Googlebot proves nothing:
firewalls block fake crawlers on purpose and let the real one through. Ask for Search Console instead.

## Search Console

The diagnostics and the visitor's view show what is set up; only Google can say what Google got. Ask the person for
one of:

- URL Inspection on the address, then "Test live URL": the page Google fetched, its status and whether indexing is
  allowed.
- Settings, Crawl stats: host status and the response codes of the last weeks.

## Fixes

Each fix is a separate change, shown to the person and sent only after their yes. Inside a claimed assistant audit job, the approved plan is that yes for a chosen item (the `seo-audit` skill):

| Cause | Fix |
|---|---|
| "Discourage search engines" | when `wordpress_get(domain, connection_id, "settings")` lists `blog_public`, a change through `manage`: `wordpress_write(domain, connection_id, "POST", "settings", "settings", {"blog_public": 1})`, adding `fix_check_id="1.06"` and a `fix_summary` (no `fix_page_url`) when the Site health audit lists 1.06, or inside an assistant audit job `job_id` and `job_item_id` instead, with no `fix_` values; without it, the person unticks it in the WordPress dashboard, Settings, Reading. Then, when pages still show the old tag as a visitor gets them, clear the whole site's cache once with `clear-cache` |
| SEO plugin, one page | the `seo-fields` skill: `robots_index` `index` or `default` |
| SEO plugin, a post type or archive | the `seo-fields` skill's settings: `noindex.{type}` off |
| A plugin or theme | name the plugin and the setting; deactivating a plugin goes through `manage` |
| Maintenance or coming-soon | the person turns it off in the plugin's settings |
| robots.txt file | the person or their host edits or removes the file |
| Host or firewall | the person allows Google's crawler at the host or CDN |

Then clear the page's cache with `clear-cache` and check the page again as a visitor.

## When the site refuses

| The answer says | Next step |
|---|---|
| This site is not open to that kind of change from here | The site's access level is lower; use the visitor's view and Search Console, and say the site's own view is missing |
| `url_not_on_site` (status 422) | `url` must be a path or an address on this site |
| The site's SEO plugin is too old for that | Update SEO Toolkit for WordPress under Plugins in the WordPress dashboard, or ask the provider |

Other answers are in `manage`.

## Never

- Deactivate a plugin to see whether the site comes back in search. Name the plugin and the setting; the person
  decides.
- Change robots.txt, a firewall or a server file.
- Send requests that pretend to be Google's crawler, or fetch many pages in a burst.
