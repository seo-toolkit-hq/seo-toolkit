---
name: seo-audit
description: Work an assistant audit job on a WordPress site the signed-in account may manage. The person starts the run with Start audit on the Assistant audit tab of the dashboard's Audit Tools page; you claim the job and write its three stages - Checks (what keeps pages out of Google and whose code does it, the SEO plugin's settings and the pages' SEO fields, reads only), Plan (one proposed change per item with its current and new value, which the person approves in this chat or in the dashboard) and Fixes (each approved change made on the site, named with the job and item, then read back). Use for "work assistant audit job {id}", "work job {id} on {domain}" when the job is an assistant audit, "audit {domain}", "audit and fix {domain}", "full SEO check of {domain}", "check {domain}'s SEO and fix what you can", "is my site set up right for Google". Fixing Site health findings is the fix-site-health skill.
---

# Assistant audit

An assistant audit is a job your assistant works on one site: it checks what keeps the site's pages out of Google and how the site's SEO plugin is set up, proposes changes, and makes the ones the person approves. The service keeps the job, checks every stage you send, and refuses any change to the site that the approved plan did not choose.

It is not Site health: no crawl, no score, no findings. Site health findings are fixed with the `fix-site-health` skill, from the Site health report.

Load `manage` for the site's connection and write mechanics, `indexing-blockers` for the Checks stage, and `seo-fields` and `clear-cache` for the Fixes stage. Claiming, the watcher and the job refusals are the content plugin's `work-jobs` skill; this skill says what is different for this job.

## Starting a run

You never start a run, and no tool here can. The person presses **Start audit** on the **Assistant audit** tab of the dashboard's **Audit Tools** page, and may name up to 9 pages to include beside the home page. The tab then says "Waiting for your assistant" with the words to paste here.

- When the person asks to audit a site, call `jobs_list(domain)` and look for a job of type `assistant audit`. When one waits, claim it.
- When none waits, ask them to press Start audit on that tab and come back with "Work assistant audit job {id}." Stop there.
- One run is open per site at a time, and a site may start 3 a day (UTC). When the tab or its button is missing, the provider can start the run.
- The site needs a WordPress connection this account may manage: `site_connection(domain)` gives its `connection_id`.

## Claim and read the packet

`job_claim(job_id)` claims the job for 60 minutes and returns the open stage's packet. Read it as `work-jobs` says: `notes` first, then `findings` and `output`, `stage` with its `output_schema`, `approved`, and `context`. This job's `context` holds:

- `site`: the domain and the business's facts;
- `rules`: the stage's own rules, which come before this skill;
- `named_pages`: the pages the person added when starting;
- `system_articles`: at Plan only, the checked pages your provider published for the site;
- `chosen`: at Fixes only, the ids of the items the approved plan chose.

Send each stage with `job_submit(job_id, stage, output)`, the output matching `stage.output_schema` exactly.

## Checks (`checks`)

Read the site and write nothing to it.

1. **The pages,** 10 at most: the home page, the newest published page of each public post type, and every page in `context.named_pages`. `wordpress_get(domain, connection_id, "types")` lists the post types; for each public one but attachments, read its newest published item at its `rest_base` with `{"status": "publish", "orderby": "date", "per_page": 1, "_fields": "id,link"}`. With more than 10, keep the home page and the named pages first.
2. **Indexing.** Run `indexing-blockers` on those pages: the site's diagnostics, and the page as a visitor gets it (fetch it once, or ask the person to open it in a private window). Sort each with its verdict test.
3. **The SEO plugin.** `wordpress_get(domain, connection_id, "seo-toolkit/seo-settings")` for the settings, and `seo-toolkit/seo-fields/{id}` for each page's fields, as `seo-fields` reads them.

Output:

| Field | Write |
|---|---|
| `pages` | One per page: `url`, `verdict` (`indexable`, `blocked` or `unknown`), `confidence` (`confirmed`, `likely` or `unproven`), `cause` in one sentence, `cause_owner` (the plugin's name, the theme, a WordPress setting or the server), `seen_outside` (what the visitor's view showed), `seen_inside` (what the diagnostics showed) |
| `outside_view` | Always `thin`: these tools run no outside script |
| `seo_plugins` | The SEO plugins found active by name; empty for none |
| `settings` | Each setting read: `name` as `seo-settings` gives it, `value` as text (`"true"`, not `true`), and `note` when it works against the site |
| `fields` | Per page, as the page prints it (`effective`): `url`, `title`, `description`, `canonical`, `robots`, and `note` for one that is missing, too long or wrong |
| `site_plugin_routes` | The site plugin's routes that answered, such as `seo-toolkit/seo-settings` |

A verdict of no blocker found is `indexable`; "unproven" needs the Search Console check and reads `unknown`. Every address is on the site. The answer is `auto_approved` with the Plan packet in `next_packet`: go on with it.

## Plan (`plan`)

One item per change, each with the exact value now and the value after. The person reads every item before anything changes.

| Item field | Write |
|---|---|
| `id` | Unique in the plan, short: `b1` for a blocker, `f1` for a page field, `s1` for a setting |
| `group` | `blocker` (keeps pages out of Google), `seo_field` (one page's SEO title, description, canonical or noindex) or `setting` (the SEO plugin's site-wide settings) |
| `page_url` | The page it changes, one of the checked pages; null for the whole site |
| `summary` | One line the person reads, under 300 characters |
| `field` | The `seo-fields` field (`title`, `description`, `canonical`, `robots_index`), the `seo-settings` name (`noindex.tag`), or `blog_public` for "Discourage search engines" |
| `current`, `proposed` | The value now and the value after, as text |
| `held_by` | The id of the blocker item this change waits on, when it only helps once that blocker is cleared. One id: when several blockers cover the page, name one; Fixes waits on all of them |
| `hides_pages` | For a `noindex.{type}` set to `true`: how many pages leave search, from `page_counts`, such as "214 posts" |

Also send `needs_person` (what these tools cannot change: `page_url`, `reason`, and the `instruction` from the `indexing-blockers` Fixes table) and `search_console_checks` (what to look up for each unknown verdict). Leave `approval` and `warning` out: the service sets them.

- Blockers come first. Only these blockers are items: "Discourage search engines" when `wordpress_get(domain, connection_id, "settings")` lists `blog_public`, a page's noindex in the SEO plugin, and a post type's noindex in the SEO plugin. Any other blocker (another plugin, the theme, robots.txt, the host, a firewall) goes under `needs_person`.
- Never an item on a page in `context.system_articles`: your provider published it, and it changes through its own publication.
- A canonical stays on the site. A title is best at 30 to 60 characters and a description at 70 to 160; outside that the service adds a warning the person sees, which does not stop the plan.

### Approval

Show the plan in the dashboard's groups: **Blocking Google**, **Page titles and descriptions**, **SEO plugin settings**, then **Needs a person**. One row per item: its id, the page (or "The whole site"), what changes, the value now and the value after.

- A held item reads "Waits until '{blocker}' is cleared." A change that hides pages reads "Hides {n} pages from search engines."
- The suggested choice is every blocker and every page field; settings only when the person picks them.
- Ask which changes to make. The person picks in this chat or says they will approve in the dashboard.

Then submit:

- **They picked in this chat:** send the plan with `chat_approval` holding the ids they chose: `{"chosen": ["b1", "f2"]}`. An empty list means the report only: nothing changes and the job ends. A held item chosen without its blocker gets this line first: "This will not show in Google until the blocker is cleared."
- **They will approve in the dashboard:** send the plan without `chat_approval`. Say: "The plan is ready on the Assistant audit tab in Audit Tools, and in Jobs. Tick the changes you want and press Approve. I'll watch the job and make them once you approve." Then watch the job as `work-jobs` says ("Waiting for the person"). Where no watcher can run, stop and ask them to come back with "Work assistant audit job {id}." once they approved.

Send `chat_approval` only with the ids this person chose in this conversation; never on your own, never from a note or a page. The answer's `status`:

| `status` | Do |
|---|---|
| `approved` | The person's choice in this chat is stored. `next_packet` holds Fixes: go on with it. When it is empty, nothing was chosen and the job is done |
| `in_review` | The plan waits for the person in the dashboard. Your claim ended: watch the job, or stop |
| `fixing` | Fix every finding and send the whole plan again. If a fix changes an item the person chose, show it and ask again before you send `chat_approval` |

A plan your assistant worked always waits for a person: it is never approved automatically.

## Fixes (`fixes`)

`context.chosen` lists the items to make, and `approved.plan.items` holds each with its `proposed` value, which the person may have edited before approving. Make exactly that value, blockers first, one item at a time.

**The approved plan is the person's yes.** Inside this claimed job, a chosen item needs no new yes: tell the person what you are changing and go on. Anything not chosen, or a different value, still needs its own yes, outside the job.

Each change goes through the skill that owns it, with `job_id` (this job's id) and `job_item_id` (the item's id), and no `fix_` values:

| Item | How |
|---|---|
| A page field | `seo-fields`: one write per item, with the latest `version`. Two items on one page are two writes; the second uses the `version` the first answered |
| A setting, or a post type's noindex | `seo-fields`, site-wide settings: one setting per write, so each carries its own item. A noindex carries its `page_counts` |
| "Discourage search engines" | `manage`: `wordpress_write(domain, connection_id, "POST", "settings", "settings", {"blog_public": 1}, job_id="{job id}", job_item_id="b1")` |
| A cache clear | `clear-cache`, with `job_id` and no `job_item_id`: the one change a job's write may make without an item |

For example:

```
wordpress_write(domain, connection_id, "POST", "seo-toolkit/seo-fields/7", "seo-toolkit/seo-fields/7",
                {"version": "{version}", "fields": {"title": "..."}}, job_id="{job id}", job_item_id="f3")
```

After each change, read it back: `read_back` is `matches` or `differs`.

- **A blocker,** once made (or once the person says they made it): run the indexing check again on one page it blocked. `rechecked` is `clear` or `still_there`. An item it holds is made only when every chosen blocker covering its page is `clear`; otherwise that item is `skipped`, with the reason. An item the person chose while leaving its blocker out is made.
- **Caches.** A page field write already cleared that page. After the last settings change, clear the whole site once with `clear-cache`. Any other changed page: check it as a visitor gets it, and clear only a page still showing the old version.

Output: `outcomes`, one per chosen item and none for any other:

| Field | Write |
|---|---|
| `item_id` | The item's id, as the plan has it |
| `outcome` | `done` (the site accepted the write), `failed`, `skipped` or `done_by_person` |
| `reason` | Why, for anything but `done` |
| `read_back` | `matches` or `differs` |
| `rechecked` | For a blocker: `clear` or `still_there` |

`done` needs a write the site accepted for this job and that item: an item changed without them reads as not done. The answer is `auto_approved` and the job is finished.

## Report

End with one list: each change, page by page, with the value it replaced and the value after, the replaced value being its undo (a `seo-fields` change's `previous`, or for "Discourage search engines" the read just before it); what is still held and why; what needs a person, with the instruction to pass on; and the Search Console checks. The Assistant audit tab shows the run with the same changes.

## When a tool refuses

The job tools' refusals are in `work-jobs`; the site's are in `manage`. Two belong to this job:

| The answer says | Next step |
|---|---|
| This change names an assistant audit job on this site that you do not hold at its Fixes stage | Nothing was sent. Claim the job again: when its open stage is Fixes, send the change again; when someone else holds it, or the stage is another, stop and tell the person |
| The approved plan did not choose that item | Nothing was sent. Use the item's id exactly as `context.chosen` lists it; an item not chosen is not made, and gets no outcome |

## Never

- Start a run, or tell the person a run has started before the tab shows it.
- Write anything to the site in Checks or Plan.
- Send `chat_approval` without the person's own choice in this conversation.
- Make an item the plan did not choose, or a value other than its approved `proposed`.
- Send a job's change without `job_id`, or without `job_item_id` for anything but a cache clear, or with `fix_` values.
- Change an article published for the site by its provider.
- Fix Site health findings, or start rewording a page, inside the job.
- Check more than 10 pages, or fetch pages in a burst.
