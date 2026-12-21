---
name: manage
description: Manage a WordPress site the signed-in account may edit - read and change posts, pages, media (with image, PDF and video uploads), menus, categories, comments, widgets, templates and settings, site-wide CSS on any theme, Elementor pages and templates, and the addresses the FAQ pages and the articles sit under, and where the site allows it, users, plugins and themes. Every change is shown to the person and sent only after their yes. Use for "edit the about page on {domain}", "add a link to the menu", "add this CSS to every page", "fix the spacing on the blog posts", "change the heading on the Elementor home page", "move the FAQs to /faq/", "move the articles under /blog/", "change the site title", "which plugins are active on {domain}", "restore the previous version of a post", "draft a new page", "upload this image to {domain}", "set the featured image".
---

# WordPress management

The tools act on the live site through its stored connection: WordPress's own routes under wp/v2, and a few routes of the site's SEO Toolkit plugin that start with `seo-toolkit/`. A read changes nothing. A write changes the live site at once, for every visitor.

## Find the site and its connection

1. `wordpress_sites()` lists the domains whose WordPress site this account may manage: its own, and for a reseller, those of the accounts directly under it. A domain further down can be read with the reports plugin but not managed here.
2. `site_connection(domain)` gives the site's connections. Use the `connection_id` of the one whose `platform` is wordpress. A site without one has no WordPress connection, so nothing here applies to it.
3. `wordpress_routes(domain, connection_id)` gives the site's access level and the route groups it opens: content, configuration, users, plugins_and_themes. Check it before offering user, plugin or theme work.

## Read

`wordpress_get(domain, connection_id, route, params)`. The route is the WordPress route under wp/v2, such as `pages` or `posts/412`; query values go in `params`, such as `{"search": "about", "_fields": "id,title,link,status"}`.

- Use `_fields` and `per_page` to keep answers small. An answer cut short says `truncated: true`.
- Use `{"context": "edit"}` before a change, to see the raw text that will be edited.
- A list answer carries `total` and `total_pages`.

The routes, fields and filters are in `references/content-and-configuration.md`. For users, plugins and themes, load `references/users-plugins-themes.md`.

## Change

Follow these steps for every write, one change at a time.

1. **Read first.** Fetch the item with `context=edit`, so the change starts from what the site holds now.
2. **Show the change.** Name the site, the method, the route, and each field with its current and new value. For long text, show the changed passage, not the whole page.
3. **Wait for a clear yes.** A yes to an earlier change does not cover this one. Asking for a change is not a yes to the exact values you chose.
4. **Send it:** `wordpress_write(domain, connection_id, method, route, confirm_route, body)`. `method` is POST (create, or update), PUT (update) or DELETE. `confirm_route` repeats `route` exactly. The body holds only the fields that change. A write is sent once and never retried.
5. **Read it back** and tell the person what the site now shows, with the page address.

If no answer comes back from a write, the change may or may not have been made: read the item before trying again.

**Inside an assistant audit job.** In a claimed assistant audit job at its Fixes stage, the approved plan is your yes for a chosen item: steps 2 and 3 become telling the person what you change, with its approved value, and no new yes. Add `job_id` (the job's id) and `job_item_id` (the item's id) to the write, and no `fix_` values: `wordpress_write(domain, connection_id, "POST", "settings", "settings", {"blog_public": 1}, job_id="{job id}", job_item_id="b1")`. Anything the plan did not choose still needs the person's own yes, and goes without the job. The `seo-audit` skill says the rest.

## Upload a file

An upload is a write, so the steps above apply: show the person the file's address, the name and the alt text, and wait for their yes.

`wordpress_write(domain, connection_id, "POST", "media", "media", body)`, where the body names the file with `source_url` (a public address that opens the file itself, not a page showing it) and carries `alt_text`, and `title` or `caption` when wanted. The answer holds the new item's `id` and its address on the site: use the id as a post's or page's `featured_media`, or the address in the content.

- Allowed: JPEG, PNG, GIF, WebP, PDF, MP4 and WebM. An image can be 10 MB, a PDF 20 MB, a video 64 MB.
- Always give an image an `alt_text` that says what it shows.
- Prefer `source_url`. `file_base64` sends the file inline and is for small files that have no public address (5 MB at most).
- A large video can take longer than these tools wait. If no answer comes back, list the newest `media` before trying again, so the file is not uploaded twice.
- An uploaded file cannot be deleted from here (media has no trash), so check the address before sending.

## Site-wide CSS

For a CSS rule that must reach every page, on any theme, use `seo-toolkit/site-css`. Global styles only reach the page on a block theme, so on a classic theme such as Hello Elementor they are accepted and never show.

1. **Read the block** with `wordpress_get(domain, connection_id, "seo-toolkit/site-css")`. Keep it: it is the undo.
2. **Show the change:** the rule you will add or change, and where it goes. Wait for a clear yes.
3. **Send the whole block back** with every rule already there and the change: `wordpress_write(domain, connection_id, "PUT", "seo-toolkit/site-css", "seo-toolkit/site-css", {"css": "..."})`.
4. **Check** a post, the blog page and an archive, with `?v=` and a new number added to each address so a cache does not answer.

The block cannot contain `<`. The details are in `references/site-css-and-elementor.md`.

## Elementor pages and templates

A page built with Elementor keeps its layout in Elementor's own data: a write to `pages/{id}` changes nothing a visitor sees on it. Load `references/site-css-and-elementor.md`, then:

1. **Find the document** in `wordpress_get(domain, connection_id, "seo-toolkit/elementor/documents", {"search": "..."})`. Headers, footers and post templates are listed too. Each item's `id` is the `{id}` of the steps below.
2. **Read the page's builder** with `wordpress_get(domain, connection_id, "seo-toolkit/page-builder", {"post": "{id}"})`, with the `id` from step 1. When `page.switched_off` is true, the builder's code is no longer active and the site shows the page's own text: write nothing to the builder's data and tell the person the page's builder is switched off. A `page.builder` other than `elementor` is not changed through these routes.
   This read is also the check for adding a section. When it answers that the site's SEO plugin is too old for that, the plugin cannot add a section yet: tell the person to update SEO Toolkit for WordPress under Plugins in the WordPress dashboard, or to ask the provider, and send no `add`. A write of `changes` alone still goes on to step 3: the Elementor routes refuse a page Elementor no longer runs.
3. **Read the outline** with `wordpress_get(domain, connection_id, "seo-toolkit/elementor/documents/{id}")`, find the element by its summary, and read its settings with `{"elements": "{element id}"}`.
4. **Show the change:** each element, each setting, its current and new value. Wait for a clear yes. A header, footer or post template shows on every page that uses it: say so.
5. **Send it** with the outline's `version`: `wordpress_write(domain, connection_id, "POST", "seo-toolkit/elementor/documents/{id}", "seo-toolkit/elementor/documents/{id}", {"version": "...", "changes": [{"id": "...", "settings": {...}}]})`.
   To add a section, send `add` in the place of `changes` or beside it: `"add": [{"after": "{element id}", "heading": "...", "level": 2, "html": "<p>...</p>"}]`. Before it, show the person the heading, the text and where it goes (the section follows the top-level element that holds the `after` element, named by its summary), and wait for a clear yes. Send `add` only when step 2's read did not say the plugin is too old. After the write, check the answer holds `added`: without it, the section was not added, because the plugin is too old for it (`references/site-css-and-elementor.md` says what to tell the person). Then read the page as visitors get it, with `?v=` and a new number, and check the section is there.
6. **Keep the answer.** Its `previous` values are the undo. Read the page back with `?v=` and a new number.

Sections can be added, up to 10 in one write. Elements cannot be moved or removed here: a section is taken out in the WordPress dashboard, where Elementor's History panel undoes the save.

## FAQ address

The site's FAQ pages all sit under one address, such as `/faq/{question}/`. `seo-toolkit/faq-base` reads and moves it. A move changes the address of every FAQ page at once, so do it only when the person asks. Load `references/faq-address.md`, then:

1. **Read it** with `wordpress_get(domain, connection_id, "seo-toolkit/faq-base")`. `slug` is the base now. Keep it: it is the undo. `free` lists the suggested bases nothing else on the site uses.
2. **Choose the base** with the person: `faq` unless they name another, or a word in the site's language. One lowercase word, with hyphens if needed.
3. **Show the change:** the site, the base now and the new one, and that every FAQ address moves while the old ones forward. Wait for a clear yes.
4. **Send it:** `wordpress_write(domain, connection_id, "PUT", "seo-toolkit/faq-base", "seo-toolkit/faq-base", {"slug": "faq"})`.
5. **Check** a FAQ page at its new address, and at its old one, which should forward. Add `?v=` and a new number to each so a cache does not answer.

A page the site already has exactly at the new base stays where it is, and the FAQ pages sit under it.

## Blog address

The articles published through SEO Toolkit can all sit under one address, such as `/blog/{article}/`. `seo-toolkit/blog-base` reads and moves it. It is off until someone sets it, and only those articles move: posts the site owner wrote stay where they are. A move changes the address of every one of those articles at once, and search history splits at the old addresses, so do it only when the person asks. Load `references/blog-address.md`, then:

1. **Read it** with `wordpress_get(domain, connection_id, "seo-toolkit/blog-base")`. `slug` is the base now, `""` when off. Keep it: it is the undo. Tell the person `posts`, how many articles move, and `index`, the page at the base that lists them, or that there is none. Also take one article's address now from `articles(domain)`: the `address` of the first item whose `status` is published. After the move that list shows the new one.
2. **Choose the base** with the person: `blog` unless they name another, or a word in the site's language. One lowercase word, with hyphens if needed.
3. **Show the change:** the site, the base now and the new one, how many articles move, that article's address now and after the move (the base, then the same last part), and that the old addresses forward. Wait for a clear yes.
4. **Send it:** `wordpress_write(domain, connection_id, "PUT", "seo-toolkit/blog-base", "seo-toolkit/blog-base", {"slug": "blog"})`, then read it again as in step 1.
5. **Check** the article from step 1 at its old address, which should forward, and at its new one. Add `?v=` and a new number to each so a cache does not answer. On the new page, the canonical and `og:url` should be the new address.
6. **Clear the cache.** The article addresses kept for the domain, and the links between the articles, are updated on their own: nothing to do there. Then clear the whole site's cache once with the `clear-cache` skill.

When `index` is null, no page lists the articles at the base: say so, and offer the dashboard's Blog archive switch, or a page of the site's own published at that address.

## Delete and undo

- A delete moves posts, pages, comments, reusable blocks and templates to the trash, and a widget to the inactive widgets. The person can restore them in the WordPress dashboard.
- Media, categories, tags, menus, menu items and users have no trash, so WordPress refuses to delete them here. They are deleted in the WordPress dashboard.
- A plugin cannot be deleted here: deleting one removes its files for good, so the tools refuse it. Deactivate it instead with `status: inactive`, which can be undone. If it must go for good, the person deletes it in the WordPress dashboard under Plugins.
- **Undo a post or page edit with its revisions.** List them with `wordpress_get(domain, connection_id, "posts/{id}/revisions")` (or `pages/{id}/revisions`), show the person the version to go back to, and after their yes write its `title`, `content` and `excerpt` back to `posts/{id}`.

## What cannot be done here

- Application passwords, for any user.
- Changing the WordPress user that publishes the site's articles, or deactivating the plugin that publishes them (SEO Toolkit for WordPress).
- Deleting any plugin. Deactivate it instead.
- Changing the site address or the permalink structure: every published post would move, with nothing forwarding the old addresses. The person asks their provider. The structure stays as it is; only the FAQ and blog address bases above can move, and they forward.
- Routes outside wp/v2 other than the `seo-toolkit/` ones above, `seo-toolkit/cache` (the `clear-cache` skill), `seo-toolkit/seo-fields` and `seo-toolkit/seo-settings` (the `seo-fields` skill), `seo-toolkit/indexing-diagnostics` (the `indexing-blockers` skill), such as a shop or form plugin's own routes.
- Moving or removing Elementor elements, and Elementor's global colours, fonts and site settings.

## When a tool refuses

The tools answer in plain words. Pass the message on and add the next step:

| The answer says | Next step |
|---|---|
| You can read {domain} but not manage its site | The site belongs to an account further down. Its own account, or the reseller directly above it, can make the change |
| This site is not open to that kind of change from here | The site's access level is lower. `wordpress_routes` shows what it allows; the provider can raise it |
| That WordPress route is not open to these tools | Offer the nearest open route, or the WordPress dashboard |
| A plugin cannot be deleted | Offer to deactivate it instead. To remove it for good, the person uses the WordPress dashboard |
| The site refused the stored connection | Nothing the person did. Their provider needs to look at the site's connection |
| The upload is not valid, the file could not be downloaded, is too large, or is not an allowed type | Nothing was sent. Fix what the message names: a direct public address, a smaller file, or an allowed type |
| The site did not answer | A firewall, a challenge page or a slow host. Try again in a few minutes |
| This site has had its 30 calls for this minute | Wait the seconds it gives. Batch reads with `per_page` and `_fields` |
| confirm_route must repeat route exactly | Nothing was sent. Repeat the route exactly |
| The site's SEO plugin is too old for that | Update SEO Toolkit for WordPress under Plugins in the WordPress dashboard, or ask the provider |
| This change names an assistant audit job that you do not hold at its Fixes stage | Nothing was sent. Claim the job again; the `seo-audit` skill says what follows |
| The approved plan did not choose that item | Nothing was sent. Make only the items the plan chose, each with its own id |

A WordPress error comes back with WordPress's own status and message: explain it from the table in the content reference. For the `seo-toolkit/` routes, use the table in `references/site-css-and-elementor.md`, `references/faq-address.md` for the FAQ address, or `references/blog-address.md` for the blog address.

## Never

- Send a write the person has not approved in this conversation, or more than the change they approved. Inside a claimed assistant audit job, the approved plan is that approval, for the items it chose and their values only.
- Guess an id: read it from the site first.
- Change an administrator account, or install or deactivate a plugin, without saying what it means for the site.
