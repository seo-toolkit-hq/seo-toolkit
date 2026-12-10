---
name: wordpress
description: Set up a domain's WordPress publishing from its address, a WordPress username and an application password sent by one-time link, for admin accounts - save and check the connection, get the SEO plugin installed, fill in the business details when they are missing, add the homepage's Organization schema, add authors (a new WordPress user or an existing one) with their profile pages and Person schema, and finish with a health check and the readiness verdict. Also change a site's login, update an author everywhere they show, or remove a connection, author or profile. Every change is shown first and sent after the person types the domain again. Use for "connect {domain} to WordPress", "set up publishing for {domain}", "here is the application password for {domain}", "add an author to {domain}", "update the author bio on {domain}", "fix the organization schema on {domain}", "is {domain} ready to publish".
---

# Set up WordPress publishing

**These tools change the live WordPress site and its publishing setup.** Never act beyond what the person asked; one change per yes.

## Who can use it

Call `whoami()` first. Only an **admin** account can set up a site. When the role is `reseller` or `account`, say that site setup is done by the provider or on the dashboard's publishing set-up page, and stop: call no setup tool.

When a tool answers that site setup is not open from this connector yet, say so and point to the dashboard's publishing set-up page.

## The login

- The person gives four things: the domain, the site's address, a WordPress username and an application password.
- The username is the **login or email** of an **Administrator** (Users > Profile shows it), not a display name. The checks make draft pages and posts, upload a test image, write schema through the SEO plugin and add author users: an Administrator can do all of that.
- An application password is made in WordPress under Users > Profile > Application Passwords. It is not the person's own password: if what they give looks like a normal password, ask for an application password instead.
- **The password never goes through the chat**, so don't ask for it there. The real `wordpress_connect` leaves the application password out and answers a `password_link` (one use, 15 minutes); the password reaches the site's connection through it:
  - **With a shell and the password in a file (Claude Code):** never open, print or search the password column. To see the file's sites, run `python3 scripts/send_password.py {file}` from this skill's folder: it lists each row's `domain`, `site_url` and `username` by column name, never the password. From there, run `python3 scripts/send_password.py {password_link} {file} {domain}`: the file needs the columns `domain` and `app_pass`, one row for the domain. It prints the new connection or why it failed, never the password.
  - **Without a shell, or without a file (Claude on the web, the desktop app's chat):** give the person the link: "open this within 15 minutes and paste the application password". When they say it is done, `setup_status` gives the connection id.
  - The link only saves the password; it is not tried until the check, so a typo still answers connected, and step 3's `connection_check` is the proof. If the site refuses the login there, a new password goes through a new link (the same real call with the connection id).
  - A save the link refuses keeps it open for another try until it expires; after that, the same real call gives a new one.
- If the person pastes the password into the chat anyway, pass it to `wordpress_connect` in the real call: it is already in the conversation. **Never repeat it, show it, store it, or put it anywhere else.** The tool masks it in the dry run.

## Before a change

- Run it first with dry run on (the default), show what would change, and get a clear yes.
- The person **types the domain** again. Pass exactly what they typed as the confirmation; never fill it in yourself.
- A yes to one change does not cover the next.

## Steps

| # | Step | How | Done when |
|---|---|---|---|
| 1 | Look | `setup_status(domain)` | The domain is found. A connection whose platform is not WordPress: stop, a domain publishes one way. A WordPress connection already there: say so, then go to step 3, or step 2 with its connection id when the person brought a new login or address |
| 2 | Connect | `wordpress_connect` as a dry run, show it, the person types the domain, then send it: it answers a `password_link`, and the password goes through it ("The login") | The script's answer, or `setup_status` once the person says it is done, shows the new connection, not checked yet |
| 3 | Check | `connection_check(domain, connection_id)` | healthy is true and the seo_plugin check passed. Otherwise see "When the check fails" |
| 4 | Business details | Read the organization from `setup_status`. Missing, or no name: ask for the details below. Name set but no phone, address or logo: ask whether to add them. `organization_save` as a dry run, the typed domain, then save | The organization has a name |
| 5 | Homepage schema | `schema_inject(domain, confirm, "homepage", connection_id)` | It answers that the schema was found |
| 6 | Authors | Ask whether to add authors, the names articles are signed with. No: go to 8; the site can publish, but readiness stays short of complete. Yes: "Adding an author" | Each author has a profile with a page |
| 7 | Author schema | `schema_inject(domain, confirm, "profile_page", profile_id)` for each new author | Each answers that the schema was found |
| 8 | Finish | `connection_check`, then `setup_status`. Show a short table: connection, SEO plugin, business details, homepage schema, each author's page and schema, and whether the site is ready | It is ready, or the person accepts what is left |

### Business details

Ask for what is missing, in one message: business name, phone, street, city, region or state, postal code, country (two-letter code), logo address, a one- or two-sentence description, and links to the business's profiles elsewhere (Google Business Profile, Facebook, Yelp and the like). Founding date and area served are optional. Send only what the person gave; never invent a value. `schema_preview(domain, "organization")` shows the schema before or after.

If the site's SEO plugin (Yoast, Rank Math, All in One SEO) already prints an Organization, the homepage carries two. Say so; the `wordpress:seo-fields` skill reads and changes the SEO plugin's side.

### Adding an author

1. `setup_status` lists the domain's authors. Reuse one the person names; otherwise ask for first name, last name, email, job title and a short bio, and optionally a photo address, website and profile links. `author_save` as a dry run, the typed domain, then save. A refusal naming another author's email means that author exists: use it.
2. `site_users(domain, connection_id)`. A user with the author's email is the author's own account: link it. Otherwise a new WordPress user is made for the author, with the subscriber role. Say which it will be.
3. `author_profile_create` as a dry run, the typed domain, then for real. When there are several authors, ask which one signs new articles by default; the first author on a site is the default anyway.
4. The answer says how many profile pages failed. None is right. A failure almost always means the SEO plugin is missing or old: fix that, then `profile_pages_create` for that author.

The login the connection uses cannot also be an author. Use a separate user.

## When the check fails

| Seen | Meaning | Next |
|---|---|---|
| The site refused the login | Wrong username or application password, a revoked password, or a security plugin blocking the WordPress REST API | Ask for the login (not the display name) and a new application password, in the file or through a new link; `wordpress_connect` with the connection id, as in "The login". If it still fails, ask whether a security plugin (Wordfence, Sucuri, iThemes) blocks application passwords |
| The site did not answer | Wrong address, the site is down, or a firewall | Check the address opens in a browser, then the host's firewall |
| Pages, posts or media failed | The user is not an Editor or Administrator, or uploads are blocked | Ask for an Administrator's login |
| The seo_plugin check failed | The SEO plugin is not installed or not active | The person downloads the plugin from the dashboard's publishing set-up page, uploads it under Plugins > Add New > Upload Plugin and activates it. When they say it is done, `plugin_status` until it shows installed, then `connection_check` |
| The plugin is installed but old | It is older than the setup needs | `plugin_update` after a yes; a plugin too old for remote updates needs a manual upload |

## Changing what is there

- **A new login or address:** `wordpress_connect` with the connection id (the password through a new link, as in "The login"), then `connection_check`.
- **The business details:** `organization_save`, then `schema_inject` for the homepage again.
- **An author's details:** a profile page is not rewritten by itself, so do all four, each confirmed:
  1. `author_save` with the author's id;
  2. `author_profile_update` for the WordPress user's name, email, bio or website;
  3. rebuild the page: `setup_delete` of the profile page (its page id and the connection id), then `profile_pages_create` for that author (the page keeps its address);
  4. `schema_inject` for the profile page.
- **The default author:** `default_set` with the connection id and the author's profile id.

## Removing

`setup_delete` needs destructive set to true, and a separate yes for each item after saying exactly what goes:

- an author profile **deletes the WordPress user and its profile page**; its posts go to another author on the same site when the person names one;
- an author is refused while they still have a profile;
- a connection removes the publishing setup only: the WordPress users and profile pages stay on the site;
- a schema removal takes the schema off the homepage or a profile page.

## Never

- Ask for the application password in the chat, or for the person's own WordPress password. Repeat, show or store an application password.
- Open, print or search a file's password column, or send a `password_link` anywhere but to the person or `send_password.py`.
- Add a second WordPress connection to a domain: change the one there.
- Invent business or author details, or copy another site's.
- Delete anything the person did not name.
