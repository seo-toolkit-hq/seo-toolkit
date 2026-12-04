---
name: fix-site-health
description: Fix a site's Site health findings on its WordPress site - read the latest audit, sort each finding into what a WordPress change can fix and what needs a person, then fix one finding at a time after the person's yes, record each change with the finding it fixes, and offer a new audit to confirm. A whole-site check runs in a fixed order - the audit, what keeps pages out of Google, one plan with those blockers first, the fixes, then the caches of changed pages only. Rewording a page is never part of it. For reseller and admin accounts, on sites the account may manage. Use for "fix the site health of {domain}", "audit and fix {domain}", "full SEO check", "fix the audit findings on {domain}", "what can you fix from the report", "fix the titles the report flagged", "were my fixes confirmed".
---

# Fixing Site health findings

The Site health report lists what is wrong with a site. This skill fixes the findings a WordPress change can fix, and
lists the rest for a person. Every change goes through `wordpress_write`, so every step of the `manage` skill
applies: read first, show the change, wait for a yes, send it, read it back. Load `manage` for write mechanics, undo
and refusals, and `references/check-fixes.md` before you plan.

The report tools answer for reseller and admin accounts only.

## Audit and fix the whole site

For "audit and fix {domain}" or a full SEO check, run these six steps in order. Indexing comes before every page fix:
a title or description does nothing on a page Google cannot index. Each step uses the skill it names, and that skill
keeps its own steps, above all showing the change and waiting for the person's yes.

1. **The audit.** `site_health(domain)`. When no audit has run, or `evidence_from` is more than 7 days old, ask the
   person to press Run audit on the Site health report (up to 5 times a day per site) and to tell you when the report
   shows a new date; then read `site_health` again. If they would rather not, go on with the last audit and put its
   date at the top of the plan. With no audit at all, stop. Then read the findings as "Read the report" says.
2. **Indexing.** Use the `indexing-blockers` skill once, on the home page plus each page listed under findings 1.04,
   1.06, 1.07, 1.08 and 1.13: at most 10 pages in all. With more, keep the home page and the pages of the most severe
   findings, and say which pages were not checked. A confirmed or likely blocker goes to the top of the plan, and
   every page it blocks is held: no change on it until the blocker is cleared. A person who asks to change a held page
   anyway, after hearing why it waits, gets the change: say it does nothing in Google until the blocker is cleared,
   and keep the blocker at the top of the report. A cause that covers the whole site
   ("Discourage search engines", a maintenance page, robots.txt blocking everything, a firewall blocking every
   visitor) holds every page. An unproven verdict holds nothing; it asks for the Search Console check.
3. **The plan.** One table, in this order: indexing blockers, with the fix and who makes it; the findings this skill
   can fix, most severe first, each held page marked "held"; SEO field and setting changes not tied to one finding (a
   blocker's noindex, a title template that fixes many pages), through `seo-fields`; what needs a person. Advisory
   findings go after the table, marked "only if you ask". A page that reads as machine-written may get a note that
   the `humanize` skill exists; never start it from here. Ask which parts to fix: the default is the blockers first,
   then the fixable findings, most severe first.
4. **Fix.** Each part goes to its skill: a finding through "Fix one finding at a time" below; a blocker's noindex or
   a setting through `seo-fields`; a blocker in another plugin only as `indexing-blockers` says; "Discourage search
   engines" as `indexing-blockers`' Fixes table says (a settings change after a yes when the site offers it); a
   blocker the person must clear as instructions, then wait for them. One yes never covers two parts. When a blocker's fix is done, run
   the indexing check again on one blocked page: clear means its held pages may go ahead; still there means they stay
   held. Clear in the diagnostics but still there for a visitor: check the page with `?v=` as `clear-cache` says; new
   with `?v=` means a cache holds the old page, and a whole-site blocker then gets step 5's one whole-site clear now.
5. **Cache.** Only for pages that changed. A `seo-fields` page change already cleared that page. Any other changed
   page: check it as a visitor gets it, as `clear-cache` says, and clear only a page still showing the old version,
   one page at a time. A settings change through `seo-fields` ends with that skill's one whole-site clear: that is this
   step's clear, not a second one. After another site-wide change (the person clearing a site-wide blocker), when
   pages still show the old version, one whole-site clear, once, and no page clears after it unless a page changes
   later.
6. **Close.** As "Close" below, with each change's undo, what is still held, and any change the person made in the
   dashboard (it has no fix record; the next audit shows it). When something changed, ask the person to press Run
   audit again to confirm it.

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

## Never

- Start rewording a page as part of an audit.
- Change a page held behind an indexing blocker that is not cleared, unless the person asks for it after hearing why
  it waits.
- Rewrite text for an advisory finding, or for a thin page, unless the person asks for it by name.
- Delete anything, install or deactivate a plugin, or change a theme.
- Change a page address (its slug) without a redirect from the old address in place first.
- Change anything outside the pages the finding lists, or more than its fix needs. One exception: for a link
  finding (1.21, 8.03, 8.05) the fix is a link on another page; name that page in the plan, show its change, and
  change it only after the yes.
- Change an article published for the site by its provider (its `meta` holds a `cadeID`): the next update rewrites
  it. List it as needing a person.
- Send a change without `fix_check_id` and `fix_summary` while fixing a finding, or with a check the finding does not
  have.
