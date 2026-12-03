---
name: manage
description: Manage a WordPress site the signed-in account may edit - read and change posts, pages, media (with image, PDF and video uploads), menus, categories, comments, widgets, templates and settings, and where the site allows it, users, plugins and themes. Every change is shown to the person and sent only after their yes. Use for "edit the about page on {domain}", "add a link to the menu", "change the site title", "which plugins are active on {domain}", "restore the previous version of a post", "draft a new page", "upload this image to {domain}", "set the featured image".
---

# WordPress management

The tools act on the live site through its stored connection. A read changes nothing. A write changes the live site at once, for every visitor.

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

## Upload a file

An upload is a write, so the steps above apply: show the person the file's address, the name and the alt text, and wait for their yes.

`wordpress_write(domain, connection_id, "POST", "media", "media", body)`, where the body names the file with `source_url` (a public address that opens the file itself, not a page showing it) and carries `alt_text`, and `title` or `caption` when wanted. The answer holds the new item's `id` and its address on the site: use the id as a post's or page's `featured_media`, or the address in the content.

- Allowed: JPEG, PNG, GIF, WebP, PDF, MP4 and WebM. An image can be 10 MB, a PDF 20 MB, a video 64 MB.
- Always give an image an `alt_text` that says what it shows.
- Prefer `source_url`. `file_base64` sends the file inline and is for small files that have no public address (5 MB at most).
- A large video can take longer than these tools wait. If no answer comes back, list the newest `media` before trying again, so the file is not uploaded twice.
- An uploaded file cannot be deleted from here (media has no trash), so check the address before sending.

## Delete and undo

- A delete moves posts, pages, comments, reusable blocks and templates to the trash, and a widget to the inactive widgets. The person can restore them in the WordPress dashboard.
- Media, categories, tags, menus, menu items and users have no trash, so WordPress refuses to delete them here. They are deleted in the WordPress dashboard.
- A plugin cannot be deleted here: deleting one removes its files for good, so the tools refuse it. Deactivate it instead with `status: inactive`, which can be undone. If it must go for good, the person deletes it in the WordPress dashboard under Plugins.
- **Undo a post or page edit with its revisions.** List them with `wordpress_get(domain, connection_id, "posts/{id}/revisions")` (or `pages/{id}/revisions`), show the person the version to go back to, and after their yes write its `title`, `content` and `excerpt` back to `posts/{id}`.

## What cannot be done here

- Application passwords, for any user.
- Changing the WordPress user that publishes the site's articles, or deactivating the plugin that publishes them (SEO Toolkit for WordPress).
- Deleting any plugin. Deactivate it instead.
- Changing the site address or the permalink structure: every published article would move. The person asks their provider.
- Routes outside wp/v2, such as a shop or form plugin's own routes.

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

A WordPress error comes back with WordPress's own status and message: explain it from the table in the content reference.

## Never

- Send a write the person has not approved in this conversation, or more than the change they approved.
- Guess an id: read it from the site first.
- Change an administrator account, or install or deactivate a plugin, without saying what it means for the site.
