# Site-wide CSS and Elementor pages

Both go through the site's SEO Toolkit plugin, at routes that start with `seo-toolkit/`. A site whose plugin is out of date answers `404` with `rest_no_route`: the plugin needs updating, under Plugins in the WordPress dashboard or by the provider. The plugin's own refusals come back like any WordPress answer, with a body of `{"error": ..., "code": ...}`.

## Site-wide CSS

`seo-toolkit/site-css` holds one block of CSS that is printed in the head of every page, after the theme's, the page builder's and the Customizer's own CSS. It works on any theme: classic themes such as Hello Elementor, Astra or Divi, block themes, and sites built with Elementor.

| Call | Body | Answer |
|---|---|---|
| `wordpress_get(domain, connection_id, "seo-toolkit/site-css")` | | `{"css": ".site-header{position:relative}", "bytes": 31}` |
| `wordpress_write(domain, connection_id, "PUT", "seo-toolkit/site-css", "seo-toolkit/site-css", body)` | `{"css": "the whole block"}` | the block as stored |

- A write replaces the whole block. Read it first, keep every rule already there, and add or change only the approved rule. The block you read is the undo.
- `""` clears the block.
- The block holds up to 65,536 bytes and cannot contain `<`. Inside a CSS string, write `\3c` for it. Either refusal answers `400` with `invalid_css`, and the old block stays.
- Write selectors as the live page shows them: open the page and read its classes.
- A cache plugin or CDN can serve the old page for a while. Check with `?v=` and a new number added to the address.

## Elementor pages and templates

A page built with Elementor keeps its layout in Elementor's own data, not in `content`: a write to `pages/{id}` changes nothing a visitor sees on it. These routes change the layout through Elementor itself, which rebuilds the page's styles on its next view.

### Find the document

`wordpress_get(domain, connection_id, "seo-toolkit/elementor/documents", {"search": "about"})` lists the pages, posts and theme-builder templates built with Elementor, most recently changed first:

| Field | Holds |
|---|---|
| `id` | the document's post id |
| `title`, `status`, `link`, `modified` | as on any post |
| `post_type` | `page`, `post`, `elementor_library` (a template) or another type |
| `template_type` | `wp-page`, `wp-post`, `header`, `footer`, `single-post`, `archive`, `section`, and so on |

Filters: `type` (a `template_type`), `search`, `page`, `per_page` (up to 100). A post that is not listed is not built with Elementor: change it through `posts` or `pages`.

### Read the outline

`wordpress_get(domain, connection_id, "seo-toolkit/elementor/documents/{id}")` answers the document's `version` and its `elements` in page order:

| Field | Holds |
|---|---|
| `id` | the element's id, such as `a1b2c3d` |
| `parent`, `depth` | the element it sits in, and how deep |
| `type` | `container`, `section`, `column` or `widget` |
| `widget` | the widget's kind, such as `heading`, `text-editor`, `button` or `image` |
| `summary` | up to 120 characters of its text |

Find the element by its summary, then read its settings with `{"elements": "a1b2c3d,f00d000"}`. Settings use Elementor's own names: `title` on a heading, `editor` (HTML) on a text editor, `text` and `link` on a button, `image` on an image. Elementor 4 widgets (`e-heading`, `e-paragraph` and others) keep a setting as `{"$$type": ..., "value": ...}`: send that same shape back.

### Change it

`wordpress_write(domain, connection_id, "POST", "seo-toolkit/elementor/documents/{id}", "seo-toolkit/elementor/documents/{id}", body)` with:

```json
{"version": "4da6e840a47fa9da11ee1369a0f04e82", "changes": [{"id": "a1b2c3d", "settings": {"title": "Book a whitening visit today"}}]}
```

- `version` is the one from the outline you read.
- Up to 50 changes in one write. A setting sent as `null` goes back to the widget's default.
- Elements cannot be added, moved or removed here: that is work for the Elementor editor in the WordPress dashboard.
- A `header`, `footer`, `single-post` or `archive` template shows on every page that uses it. Say so before changing one.

The answer holds the new `version` and, under `changed`, each element's `previous` values (`null` where the setting was not set). Keep it: sending each `previous` back as that element's `settings`, with the new `version`, undoes the change. Each save also leaves a revision that Elementor's History panel in the WordPress dashboard can restore.

### When the plugin refuses

| Status and code | Means, and next step |
|---|---|
| `404` `rest_no_route` | The site's plugin is out of date. Update it under Plugins in the WordPress dashboard, or ask the provider |
| `404` `not_found` | No post has this id. List the documents again |
| `409` `elementor_inactive` | Elementor is not active on the site. Use `pages`, `posts` or the site-wide CSS |
| `409` `not_built_with_elementor` | Change the post through `posts` or `pages` |
| `409` `stale_version` | The document was saved since your read. Read the outline again and redo the change |
| `422` `unknown_element` | Use an element id from the outline |
| `422` `invalid_changes` | Send 1 to 50 changes, each `{"id": ..., "settings": {...}}` with named settings |
| `403` `not_editable` | The site would not let the connection save this document. It needs a look in the WordPress dashboard |
| `400` `invalid_css` | The CSS has a `<` or is over 65,536 bytes. The old block stays |
