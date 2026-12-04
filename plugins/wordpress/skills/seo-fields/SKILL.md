---
name: seo-fields
description: Read and change the SEO plugin fields and settings of a WordPress site the signed-in account may manage, whichever of Yoast SEO, Rank Math or All in One SEO the site runs, saved through that plugin's own code; per page the SEO title, meta description, canonical, noindex, social text and focus keyword; site-wide the title and description templates, noindex of post types and archives, the sitemap, the title separator and the Organization name and logo. Shows what the plugin stores and what visitors see, checks every change afterwards, and undoes it exactly. Every change is shown to the person and sent only after their yes. Use for "change the meta description of the about page on {domain}", "what SEO title does my home page show", "noindex the thank-you page", "the title Google shows is wrong", "turn off indexing for tag pages", "change the title separator", "is my sitemap on", "which SEO plugin does my site run", "undo the SEO change".
---

# SEO fields and settings

Load the `manage` skill first. It finds the site's connection, and its write steps apply here: show the change, wait for a clear yes, send once, check.

**Inside an assistant audit job.** In a claimed assistant audit job at its Fixes stage, the approved plan is your yes for a chosen item: make its approved value without asking again, and tell the person what you change. Send each write with `job_id` (the job's id) and `job_item_id` (the item's id), and no `fix_` values. One item per write: a page's two fields are two writes, the second with the `version` the first answered, and a settings write carries one setting. Anything the plan did not choose still needs the person's own yes, and goes without the job. The `seo-audit` skill says the rest.

The site's SEO Toolkit plugin answers `seo-toolkit/seo-fields` (one page) and `seo-toolkit/seo-settings` (the whole site) for the one SEO plugin the site runs. Every page field in one shape:

| Field | Holds | Empty (`""`) means |
|---|---|---|
| `title` | the SEO title, up to 200 characters | the SEO plugin's title template builds it |
| `description` | the meta description, up to 500 characters | the SEO plugin's default, often none |
| `canonical` | an `http` or `https` address | the page's own address |
| `robots_index` | `index`, `noindex` or `default` | `default`: the SEO plugin's setting for that post type |
| `social_title`, `social_description` | Open Graph text; Twitter cards show it too | follow `title` and `description` |
| `focus_keyword` | the SEO plugin's focus keyword. Rank Math keeps a comma list, the first being the focus | none |

## Steps for a page

1. **Find the page id.** The homepage: `wordpress_get(domain, connection_id, "settings")`, `page_on_front` when `show_on_front` is `page`. Any other address: its last path segment as `slug` in `wordpress_get(domain, connection_id, "pages", {"slug": "...", "_fields": "id,link"})`, then `posts`; keep the item whose `link` is the address.
2. **Read:** `wordpress_get(domain, connection_id, "seo-toolkit/seo-fields/{id}")` answers `plugin`, `version`, `stored` (what the SEO plugin holds) and `effective` (what it prints after its templates). Report from `effective`: that is what visitors and search engines get. An empty stored title next to a long effective one means the template builds it.
3. **Work out the change.** Only the fields that need it. A good title is about 50 to 60 characters and a description 140 to 160; both plain text, no markup. On an article published through SEO Toolkit, its plugin also sets a title from the article's keyword, and the SEO plugin's title usually wins: say which one `effective` shows.
4. **Show it and wait for a yes:** a table of field, now (`effective`, and `stored` when it differs), new. For `noindex`, say plainly that the page leaves search results; never noindex a page the person did not name.
5. **Send it once,** with the `version` you read: `wordpress_write(domain, connection_id, "POST", "seo-toolkit/seo-fields/{id}", "seo-toolkit/seo-fields/{id}", {"version": "{version}", "fields": {"title": "...", "description": "..."}})`. The answer holds `stored`, the new `version`, `previous` (the old value of each changed field) and `cache` (that page's cache was cleared). Keep `previous` and the new `version`: they are the undo.
6. **Check it:** read the same route again and compare `effective` with what you sent. A field you emptied should now show the SEO plugin's template value, and `stored` should be empty. Any other field that still shows the old or the template's value was not taken: say so and stop. Then open the page as a visitor gets it, adding `?v=` and a new number; old without `?v=` but new with it means a cache the site did not reach: use the `clear-cache` skill.

## Site-wide settings

`wordpress_get(domain, connection_id, "seo-toolkit/seo-settings")` answers `plugin`, `version`, `settings`, `unsupported`, `page_counts`, `separators` and `own_organization_schema`. `{type}` is each public post type but attachments.

| Setting | Value |
|---|---|
| `title_template.{type}`, `description_template.{type}` | text in the SEO plugin's own variables: Yoast SEO `%%title%% %%sep%% %%sitename%%`, Rank Math `%title% %sep% %sitename%`, All in One SEO `#post_title #separator_sa #site_title`. Keep the plugin's syntax; never copy one plugin's variables into another's |
| `noindex.{type}` | `true` takes every page of the type out of search and the sitemap |
| `sitemap.include.{type}` | `true` or `false` |
| `noindex.tag`, `noindex.author`, `noindex.date`, `noindex.search`, `noindex.attachment` | `true` or `false` for those archive pages |
| `sitemap.enabled` | `true` or `false` |
| `separator` | one of `separators` |
| `organization.name`, `organization.logo` | the name in the SEO plugin's Organization schema; a media library image id, `0` for none |

`unsupported` names what this SEO plugin has no setting for (Yoast SEO: `sitemap.include.*`, which follows noindex, and `noindex.search`, always on): say so, never change it.

1. **Read** the settings and say which SEO plugin runs. Thin archives (tag, author, date) indexed, a post type wrongly hidden or shown, no sitemap, titles missing the site name: those are the usual findings.
2. **Show one table and wait for a yes:** setting, now, new, and what it does to the site. For `noindex.{type}`, give the number of pages from `page_counts` that leave search: "noindex.post takes 34 published posts out of search". When `own_organization_schema` is `true` and `organization.name` is set, the home page carries two Organization schemas: tell the person; do not pick one yourself.
3. **Send it once,** up to 10 settings, with the `version` you read, and `page_counts` for every post type the change noindexes: `wordpress_write(domain, connection_id, "POST", "seo-toolkit/seo-settings", "seo-toolkit/seo-settings", {"version": "{version}", "settings": {"noindex.tag": true, "separator": "|"}, "page_counts": {"post": 34}})`. Values keep their types: `true` not `"true"`, `88` not `"88"`. The answer holds the new `version`, all `settings` and `previous`. Keep `previous` and the new `version`: they are the undo.
4. **Clear the whole site once,** after the last settings change, with the `clear-cache` skill: a setting can change every page, and the settings route clears nothing itself.
5. **Check three pages** the change touches (a post, a tag page, the home page) as a visitor gets them, as the `clear-cache` skill does. Pages wrong: say so and offer the undo.

When a settings check looks wrong:

- **Sitemap off** in Yoast SEO hands over to WordPress's own `/wp-sitemap.xml`; in Rank Math and All in One SEO the site then has no sitemap.
- **Rank Math** shows the Organization logo only on single pages, not on a home page that lists posts.
- **All in One SEO** may hold `#site_title` as the organization name: that shows the site's title.
- **Person or company.** Each SEO plugin also says whether the site represents a person or a company (Rank Math says person after a skipped setup wizard). For a person it shows a Person with `organization.name`. That choice is not changed here: the person makes it in the SEO plugin's settings.

## Undo

Send `previous` back as `fields` (or `settings`) with the latest `version`, after the person's yes. After several changes to one page, or to the settings, merge their `previous` so the earliest value of each wins, and send it once, at most 10 settings a change. An undo that sets `noindex.{type}` to `true` again carries `page_counts` like any noindex change: read the count, show it, and include it. A settings undo is followed by one whole-site cache clear, as in step 4.

## When the check looks wrong

- **Canonical on a noindexed page.** Yoast SEO and Rank Math print no canonical while a page is noindexed; All in One SEO prints it. A missing canonical there is not a failed change.
- **All in One SEO** stores a title equal to its template as empty; `effective` still shows the text.
- **Staging copies.** Yoast SEO refreshes what it prints only on a site whose WordPress environment type is `production`: elsewhere a change is stored and `effective` keeps the old values.

## When the site refuses

| The answer says | Next step |
|---|---|
| `no_seo_plugin` | None of the three is active. WordPress then prints the post title and no description: installing an SEO plugin is the person's call |
| `several_seo_plugins` | More than one is active, and both print tags. Name them; the person deactivates all but one |
| `seo_plugin_not_set_up` | Rank Math prints nothing until its setup wizard is finished or skipped in the WordPress dashboard |
| `stale_version` | Someone changed the fields or settings since you read them. Read again, show the new state, and ask again |
| `invalid_fields` | The message names the field: markup, too long, an unknown name, or a canonical that is not `http`/`https` |
| `invalid_settings` | The message names the setting: unknown or unsupported, a value of the wrong type, markup, too long, a separator not in `separators`, a logo that is not an image, or more than 10 at once |
| `page_count_mismatch` | A post type noindexed without its current page count, or with another number. The message gives the count: show it to the person and ask again |
| `not_found` | No post has that id: look it up again |
| `not_saved` | All in One SEO refused the save; pass its reason on |
| The site's SEO Toolkit plugin is too old for that | Update SEO Toolkit for WordPress under Plugins in the WordPress dashboard, or ask the provider. Until then a site running Yoast SEO can take the page fields through the page's `meta` (`fix-site-health`, `references/check-fixes.md`); Rank Math and All in One SEO need the update. Never inside an assistant audit job: there the item is `skipped` ("the site's plugin needs updating") |

Other answers are in `manage`.

## Never

- Change anything without the person's yes to the exact values, or, inside a claimed assistant audit job, beyond what its approved plan chose.
- Retry a refused change, or send `stale_version` again with an old version.
- Noindex a post type without naming how many pages leave search, or change a canonical to another domain.
- Write a title, description or template the page's own text does not support.
- Clear the whole site per setting: once, after the last settings change.
