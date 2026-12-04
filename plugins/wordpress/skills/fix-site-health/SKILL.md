---
name: fix-site-health
description: Fix a site's Site health findings on its WordPress site - read the latest audit, sort each finding into what a WordPress change can fix and what needs a person, then fix one finding at a time after the person's yes, record each change with the finding it fixes, and offer a new audit to confirm. Rewording a page is never part of it. For reseller and admin accounts, on sites the account may manage. Also works a site health fixes job, whose plan the person approves item by item. Use for "fix the site health of {domain}", "fix the audit findings on {domain}", "what can you fix from the report", "fix the titles the report flagged", "were my fixes confirmed", "work site health fix job {id}". Checking what keeps pages out of Google and how the SEO plugin is set up, with fixes, is an assistant audit, the seo-audit skill.
---

# Fixing Site health findings

The Site health report lists what is wrong with a site. This skill fixes the findings a WordPress change can fix, and
lists the rest for a person. Every change goes through `wordpress_write`, so every step of the `manage` skill
applies: read first, show the change, wait for a yes, send it, read it back. Load `manage` for write mechanics, undo
and refusals, and `references/check-fixes.md` before you plan.

The report tools answer for reseller and admin accounts only.

Two ways to work it. In this chat, below, each finding gets its own yes. As a [site health fixes job](#a-site-health-fixes-job),
the person approves one plan item by item, in this chat or in the dashboard, and the dashboard keeps the record. When
the person brings a job id, or `jobs_list` shows a job of type `site health fixes`, work the job.

## Not a whole-site audit

This skill fixes Site health findings only. For what keeps pages out of Google and how the SEO plugin is set up, the
person presses Start audit on the Assistant audit tab of the dashboard's Audit Tools page, and the `seo-audit` skill
works that job. A change made here never names that job.

## Read the report

1. `site_health(domain)` gives the score, `evidence_from` (how old the evidence is) and the checks that could not be
   measured. When it says no audit has run, offer a new audit (see Close) and stop.
2. `findings(domain)`, page by page, gives each finding: its check, result, severity, `advisory` (left out of the
   score), `fix`, up to 50 `pages` with what was seen on each, and `fixes`: the changes already made for that check,
   each with a `state` of `waiting` (no audit since), `confirmed` or `still_failing`.
3. Skip a page that has a `waiting` change for the same check, and say so. A `still_failing` change is worth a second
   look: `page_report(domain, url)` shows the page as last read and why the check still fails there.

## Find the site

`site_connection(domain)` gives the site's connections: use the `connection_id` of the WordPress one, and
`wordpress_routes(domain, connection_id)` for what it opens. When the account cannot manage the site, or the site is
not on WordPress, the plan below is a report only: every finding is listed with its fix for a person, and nothing is
changed.

Also find out which SEO plugin the site runs (`references/check-fixes.md`, "SEO plugin fields"): it decides whether
titles, descriptions, canonicals and noindex can be changed.

## Plan

Sort every finding into one of three groups with `references/check-fixes.md`:

- **I can fix** - every listed page can be fixed with a change.
- **I can fix part** - some pages or some of the fix; say which part needs a person.
- **Needs a person** - with the reason in a few words (the theme, redirects, robots.txt, the hosting, no SEO plugin,
  an article published for the site by its provider).

Show the plan as one table, most severe first: check, title, pages, group, and the reason for each manual one.
Advisory findings go in their own short list at the end, marked "only if you ask". Checks that could not be measured
are not findings: leave them out.

Ask which findings to start with. The default is the fixable ones, most severe first.

## Fix one finding at a time

For each finding the person picked:

1. **Read every affected page** with `{"context": "edit"}`: the item behind each address
   (`references/check-fixes.md`, "Finding the WordPress item behind a URL").
2. **Work out the change** for each page from the finding's `fix` and what the page holds now. Keep everything else
   on the page as it is.
3. **Show it once for the whole finding:** a table of page, field, current value, new value. For content, show the
   changed passage only.
4. **Ask once.** One yes covers the changes listed in that table and nothing else. A new page, field or value needs a
   new yes.
5. **Send each change with the finding it fixes:**

   ```
   wordpress_write(domain, connection_id, "POST", "{type}/{id}", "{type}/{id}", {the fields that change},
                   fix_check_id="4.03", fix_page_url="{the page as the finding lists it}",
                   fix_summary="Title shortened from 74 to 58 characters")
   ```

   `{type}` is `pages` or `posts`, as the lookup found the item. `fix_summary` is one line, under 300 characters, that the site owner reads in the report: what changed, with the
   old and new value when short. Leave out `fix_page_url` only for a fix that is not about one page. The report lists
   the change until an audit confirms it.
   A title, description, canonical or noindex goes through `seo-toolkit/seo-fields/{id}` instead, with the same
   finding (`references/check-fixes.md`, "SEO plugin fields").
6. **Read it back.** Check the field holds the new value: a 200 is no proof. For SEO fields compare `effective`. If it
   did not take, say so and move the finding to "needs a person".

Then go to the next finding.

## Close

Say what was fixed, page by page, what was left and why, and what needs a person, with the finding's `fix` text as
the instruction to pass on.

A change reads `waiting` until the site is read again and audited. Tell the person to press Run audit on the Site
health report: it reads the site again and then audits it, up to 5 times a day per site. Afterwards `findings` shows
each change as `confirmed` or `still_failing`.

## A site health fixes job

The person starts it from the dashboard: **Fix issues with your assistant** on the Site health report of the Audit
Tools page, or **Fix this with your assistant** on one finding. You never start one, and no tool here can. The dialog
then says "Open your assistant and say: Work job {id} on {domain}."

The job has three stages. **Audit** is the system's: it takes the report of the last 24 hours, or reads the site again
and audits it, and the job reads Processing meanwhile. **Plan** (`plan`) and **Fixes** (`fixes`) are yours. When the
report has nothing the job is about, the job ends at Audit: say so.

- `job_get(job_id)` shows where it stands. While the open stage is Audit, wait: watch the job as `work-jobs` says, or
  ask the person to come back once it reads Waiting.
- `job_claim(job_id)` at Plan returns the packet: `approved.audit` is the report the plan is written from (`findings`,
  each with `check_id`, `title`, `severity`, `page_count`, its first 10 `pages` with what was seen, and `advice`);
  `context.named` the checks the person picked; `context.system_articles` the report's pages published for the site
  by its provider; at Fixes, `context.chosen`.

### Plan

Sort each finding with `references/check-fixes.md` as Plan above does, and read every page you change first
(`{"context": "edit"}`). Then send the plan with `job_submit(job_id, "plan", output)`:

- `items`, one per change: `id` (short, unique: `f1`), `check_id` (the finding), `page_url` (one of the finding's
  pages; `null` only for a finding that lists none), `summary` (one line under 300 characters, as the report's fix
  list shows it), `field` (what changes: the `seo-fields` field, `content`, `alt_text`), `current`, `proposed`. A
  finding with more than 10 pages gets items for its first 10: the next audit lists the rest. For a link finding
  (1.21, 8.03, 8.05) whose fix is a link on another page, `page_url` stays the finding's page and `field` names the
  page that gets the link (`link on /services/`); the change goes to that page.
- `needs_person`, what no change here fixes: `check_id`, `page_url`, `reason`, and `instruction`, the finding's
  `advice` as steps.
- Never a page in `system_articles`, a canonical off the site, `approval` or `warning`.

Show the plan grouped by finding, most severe first, one row per change (the page or "The whole site", what changes,
the value now and after), then **Needs a person**. Ask which changes to make, then approve as the `seo-audit` skill
says: `chat_approval` with the ids they picked in this chat, or no `chat_approval` and "The plan is ready in Jobs, and
on the Site health report in Audit Tools. Tick the changes you want and press Approve." A plan your assistant worked
always waits for a person.

### Fixes

`context.chosen` lists the items to make and `approved.plan.items` their approved `proposed` values. The approved plan
is the person's yes for each chosen item: tell the person what you are changing and go on. Make each through Fix one
finding at a time's steps 1, 5 and 6, with `job_id` and `job_item_id` instead of the `fix_` values; the report lists
each change under its finding by itself.

```
wordpress_write(domain, connection_id, "POST", "seo-toolkit/seo-fields/7", "seo-toolkit/seo-fields/7",
                {"version": "{version}", "fields": {"title": "..."}}, job_id="{job id}", job_item_id="f1")
```

Send `fixes` with `outcomes`, one per chosen item: `item_id`, `outcome` (`done`, `failed`, `skipped`,
`done_by_person`), `reason` for anything but `done`, and `read_back` (`matches` or `differs`). `done` needs a change
the site accepted for this job and item. Then report each change with the value it replaced and the value after,
what failed and why, and what needs a person. Each change reads Waiting on the report until the next audit: tell the
person to press Run audit to confirm them.

The job's refusals are the `seo-audit` skill's: a change for a job you do not hold at Fixes, or for an item the plan
did not choose, sends nothing.

## Never

- Rewrite text for an advisory finding, or for a thin page, unless the person asks for it by name.
- Delete anything, install or deactivate a plugin, or change a theme.
- Change a page address (its slug) without a redirect from the old address in place first.
- Change anything outside the pages the finding lists, or more than its fix needs. One exception: for a link
  finding (1.21, 8.03, 8.05) the fix is a link on another page; name that page in the plan, show its change, and
  change it only after the yes.
- Change an article published for the site by its provider (its `meta` holds a `cadeID`): the next update rewrites
  it. List it as needing a person.
- Outside a job, send a change without `fix_check_id` and `fix_summary` while fixing a finding, or with a check the
  finding does not have. Inside a job, send `job_id` and `job_item_id`, never `fix_` values.
- In a job, change anything before the plan is approved, an item the plan did not choose, or a value other than its
  approved `proposed`.
