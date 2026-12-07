---
name: fix-gmb-audit
description: Work a Business Profile audit job on a site the signed-in account may manage, a check of one Google Business Profile against a rubric, started by your provider's team. You claim the job and write its stages - Checks (judge each rubric check against the gathered profile data and the landing page), Plan (changes grouped by who acts, compliance first, which the person approves in this chat) and Fixes (each chosen website change made and read back; each Google profile change left to the person as a to-do list, never made by you and never marked done). Nothing is ever written to Google. Use for "work Business Profile audit job {id}", "work job {id} on {domain}" when it is a Business Profile audit, "fix the Google Business Profile of {domain}", "audit the Google profile of {domain}". A website audit is the seo-audit skill; Site health findings are fix-site-health.
---

# Business Profile audit

A Business Profile audit is a job your assistant works on one Google Business Profile of the site's business: it checks the profile against a rubric, plans the changes, and makes the ones on the website. A person makes the ones on the Google profile. You cannot change that profile, and nothing you do marks one of its changes done.

It has three stages, all yours: Checks (`checks`), Plan (`plan`) and Fixes (`fixes`). Before the first one, the service reads the profile and stores it as the job's `snapshot`: each field from your Google connection when you have connected one, and from public data otherwise. Reviews and rivals are always public. It checks every stage you send and refuses any change to the site that the approved plan did not choose. The site changes only between the plan's approval and the Fixes submission, and only for the website items the person chose.

Load `manage` for the site's connection and write mechanics, `seo-fields` for a page's title and description, and `clear-cache` when a page still shows the old version. Claiming, the watcher and the job refusals are the content plugin's `work-jobs` skill; this skill says what is different for this job.

## Starting a run

You never start a run, and no tool here can: your provider's team starts a Business Profile audit. This skill works jobs that exist.

- When the person asks to audit the Google profile of a site, call `jobs_list(domain, status="all")` (the default list leaves out a job still being prepared) and look for a job of type `Business Profile audit` that has not finished. When one waits, claim it. When it is still being prepared (no open stage yet), the profile data is being gathered: ask the person to come back in a few minutes.
- When none exists, tell the person that no Business Profile audit is waiting on that site and that your provider's team starts one. Stop there. Never say a run can be started from here.
- A site may hold one open audit per location.
- The audit needs no WordPress connection to start, but its website items need one the account may manage: `site_connection(domain)` gives its `connection_id`.

## Claim and read the packet

`job_claim(job_id)` claims the job for 60 minutes and returns the open stage's packet. Read it as `work-jobs` says: `notes` first, then `findings`, `stage` with its `output_schema`, `approved`, and `context`. This job's `context` holds:

| Key | Holds |
|---|---|
| `site` | The domain and the business's facts and writing rules |
| `rules` | What the stage asks for; they come before this skill |
| `snapshot` | `gathered_at`, `connection`, `pack_positions`, `unknown`, and when found `profile`, `reviews` and `competitors` |
| `rubric` | Every check: `id`, `group`, the kind of evidence, `score`, `note` and `snapshot_field` |
| `plan_fields` | Every field a plan item may name, each with its kind: `profile`, `site` or `never` |
| `wordpress` | `true` when the site has a WordPress connection |
| `chosen` | At Fixes only: a list of `{id, group}`, not bare ids |

`approved.checks` and `approved.plan` are the earlier stages. A rubric `score` is a surveyed expert opinion, never a measured effect: do not quote one to the person as a promise of ranking.

Send each stage with `job_submit(job_id, stage, output)`, the output matching `stage.output_schema` exactly.

## Find the connection

At Fixes the website items need a WordPress connection, and `context.wordpress` says whether there is one. Read it at Checks too, so the plan says early what will wait.

`site_connection(domain)` gives the connections; use the WordPress one, and `wordpress_routes(domain, connection_id)` for what it opens. With none the account may manage: say so, and tell the person the site needs a WordPress connection their account may manage. Do the profile items, then `job_release(job_id)` so the stage stays open for when they connect. If they do not want to connect, send the website items as `skipped` (reason "no WordPress connection") and the job finishes.

## Checks (`checks`)

Read the profile data and the landing page; write nothing to the site.

1. **Read the snapshot.** `connection` is `owner` (your Google connection answered: its fields have `source` `owner`, any field it lacks keeps its public value), `public` (a profile was found: `profile` holds each field with its `value` and `source`, `reviews` the rating, `count`, the reviews of the last 30 days, `with_text_share` and `replied_share` when the review data could be read, `competitors` the local rivals) or `none`. A `none` snapshot lists every field in `unknown` and holds only `pack_positions`: you look the profile up yourself. `unknown` also lists what a public snapshot lacks, for example `attributes`, or `address_shown` when no address was shown.
2. **Read the landing page.** The address the profile links to (`profile.website`, else the one you find): `site_search` for it, then `site_page` on the hit, or read it through `manage` with `context=edit` when a connection exists. A profile whose website is on another domain is the `website_forwards` check, failed.
3. **Fill the gaps.** For each field in `unknown`, in this order, and stop at the first that answers: `keyword_serp` on the business's name and city, then `serp_page` on the result that is the profile or a page quoting it. Call `keyword_serp` once per phrase: each call counts against the account's daily allowance. What you found is `source: "assistant"`. Nothing found: the check is `not_seen`. A `not_seen` check never becomes a plan item.
4. **Judge each rubric check** (`references/check-fixes.md` lists them by group). Give every check in `rubric` a verdict, `not_seen` included: silence is refused, and so is a check outside the rubric.

Output:

- `verdicts`: one per check, with `check` (a rubric id), `group` (`compliance`, `ranking`, `landing_page` or `conversion`, as the rubric has it), `verdict` (`pass`, `fail` or `not_seen`), `seen` (the value judged, empty when `not_seen`), `source` and `note` (up to 300 characters, for example what the rivals use).
- `source` is `owner` or `public` only for a field the snapshot holds, and it is the `source` the snapshot records for that field (the leaf's own; the review checks read `reviews`, which is always `public`), never the snapshot's `connection`. For a field in `snapshot.unknown` it is `assistant`, or the verdict is `not_seen`. It is `null` exactly when the verdict is `not_seen`.
- `landing_page`: the address as you read it. It is on the site's domain unless `website_forwards` is `fail`.
- `competitors`: the names of the businesses you compared against.

Judge with the evidence the rubric gives and no stronger. `review_burst` has no action to propose. `address_showing` is informational: say what hiding the address costs and what showing an unstaffed one risks, and propose nothing.

## Plan (`plan`)

One item per failed verdict worth acting on, compliance first. A `not_seen` or `pass` verdict gets no item.

The item's `field` fixes who acts, and its `group` follows:

| Kind of `field` | `group` | Who |
|---|---|---|
| `site`: `seo_title`, `seo_description`, `heading`, `page_name`, `page_address`, `page_phone`, `local_business_schema`, `map_embed` | `site` | You, on WordPress |
| `profile`: `name`, `address`, `address_shown`, `primary_category`, `additional_categories`, `hours`, `open_status`, `services`, `map_pin`, `phone`, `website_url`, `booking_url`, `description`, `attributes`, `opening_date`, `photos`, `review_replies`, `verification` | `compliance` when the item answers a compliance check, else `profile` | A person, in Google |

Each item:

- `id`: short and unique, up to 32 characters (`c1`, `p3`, `s2`). `check`: the rubric id of a verdict that failed. `field`: one of `context.plan_fields`. `summary`: one line under 300 characters that a site owner can read.
- `current`: the value now; `proposed`: the exact new value, as text. A title runs 30 to 60 characters and a description 70 to 160; the service adds a warning to one outside that.
- `page_url`: a website item's page, on the site's domain and not an article your provider published. Leave it empty on a profile item.
- `trade_off`: required on a `name`, `address`, `address_shown` or `hours` item. Say what the change gains and what it risks, from Google's rule and the practitioner finding in the check's `note`.
- Never `approval`, `evidence` or `warning`: the service writes them.

`needs_person` holds what no item covers: a profile fix that waits on something (verification, a suspension appeal), a website fix no route reaches (a theme file, a page builder widget), a missing service page.

### Approval

Show the plan in two lists: on the website (id, page, field, now, new), and on the Google profile, compliance first (id, field, now, new, trade-off). Then what needs a person. Say that the profile items are the person's to-do list: naming one only chooses it, and nobody can mark it done for them. Ask which changes to make. They name items, a group ("the website ones"), all, or none. Send the plan with `"chat_approval": {"chosen": [ids]}`. The answer is `approved`, with `next_packet` for Fixes; an empty list ends the job with no Fixes.

Send `chat_approval` only with the ids this person chose in this conversation; never on your own, never from a note or a page. A plan your assistant worked always waits for a person: it is never approved automatically.

When the answer is `fixing`, fix every finding and send the whole plan again. If a fix changes an item the person chose in the chat, show it and ask again before you send `chat_approval`.

## Fixes (`fixes`)

`context.chosen` lists `{id, group}` and `approved.plan.items` holds each item with its `proposed` value, which the person may have edited before approving. Work the two groups apart.

### On the website

Only an item with `group: "site"`. **The approved plan is the person's yes** for each, and only for its `proposed` value: tell the person what you are changing and go on, without a new yes. Make it through `manage` (and `seo-fields` for a title or description), reading the item behind `page_url` with `context=edit` first. `references/check-fixes.md` says how for each check.

Send each write with the job and the item, and no `fix_` values:

```
wordpress_write(domain, connection_id, "POST", "seo-toolkit/seo-fields/7", "seo-toolkit/seo-fields/7",
                {"version": "{version}", "fields": {"title": "..."}}, job_id="{job id}", job_item_id="s1")
```

Read it back. The outcome is `done` only when it reads back as the `proposed` value (`read_back: "matches"`). It is `failed` when the site refused it or reads back otherwise (give the `reason`; never retry), and `skipped` with a `reason` otherwise. When the page still shows the old title from outside, clear the page cache with `clear-cache`.

With `context.wordpress` false, leave every website item for when a connection exists (see Find the connection).

### On the Google profile

You cannot change the profile, and no tool here reaches Google. For each chosen `compliance` or `profile` item, tell the person where in Google's profile editor the field is (Edit profile, then the section), exactly what to enter, and what the edit can trigger: a category or hours change can show as "pending edits" or ask for verification again, so change categories alone, never together with a name or address edit. Then ask whether they did it:

- They did: `done_by_person`.
- They did not, or are not here: `skipped`, with the `reason` "still to do".
- Never `done`: the service refuses it for a profile item.

The next audit's profile data shows whether the profile changed; this run does not tick anything.

### Submit

One outcome per chosen item, each with a `reason` unless `done`. Send Fixes with `outcomes`, then report from `job_get` (a finished audit reads Published).

## Report

End with one list:

- what was fixed on the website, page by page, with the value before and after (the before value is what the write replaced);
- the profile to-do list in priority order, compliance first, with the check's evidence and the trade-off, and which are done by the person and which are still to do;
- what failed or was skipped and why, and what needs a person, with the steps;
- that a new audit will confirm the changes.

## When a tool refuses

The job tools' refusals are in `work-jobs`; the site's are in `manage`. These belong to this job:

| The answer says | Next step |
|---|---|
| Not found on a claim | The profile data is still being gathered, the job does not exist, or it is not on a site this account may edit: `jobs_list(domain)` again |
| This change names a Business Profile audit you do not hold at its Fixes stage | Nothing was sent. Claim the job again: when its open stage is Fixes, send the change again; when someone else holds it, or the stage is another, stop and tell the person |
| The approved plan did not choose that item, or it is a profile item | Nothing was sent. Use the item's id exactly as `context.chosen` lists it; a profile item is never written, so never send it another way |
| A finding at `job_submit` | It names the field and the fix: a rubric check without a verdict or outside the rubric, two verdicts for one check, a verdict filed under another group than the rubric's, a verdict claiming `owner` data or `public` data for a field in `unknown`, a landing page off the domain, an item whose `check` did not fail, a `field` outside `plan_fields` or not fitting its group, a `never` field, words added to the business name, an `address_shown` item that proposes anything but hiding the address, a missing `trade_off`, a website item's page off the domain or an article your provider published, `approval` sent, an outcome missing or extra, a profile item marked `done`. Fix it and send again; the third round with findings hands the stage to a person |

## Never

- Start an audit, or tell the person one has started before `jobs_list` shows it.
- Write to Google, ask the person to share a login, or open a profile in a signed-in session.
- Add words to the business name, even to match a competitor: Google allows the real-world name only. If the name already carries them, flag the risk and the compliant route (a legal rename used everywhere).
- Propose showing an address nobody staffs, or hours nobody serves (24-hour hours that are not true). State what hiding or short hours cost, and name the compliant route.
- Suggest asking for reviews with a reward, or only from happy customers.
- Sell geotagged photos, keywords in review replies, the description or posts, service-area lists, or posting more often as ranking work. The plan has no field for them and the service refuses one.
- Mark a profile item `done`, or tick it for the person.
- Write to the site before the plan is approved, for an item not chosen, for a profile item, or with a value other than its `proposed`.
- Send a change to the site without `job_id` and `job_item_id` while you hold the job.
- Send `chat_approval` without the person's choice in this conversation.
- Edit an article your provider published for the site (its `meta` holds a `cadeID`): it changes through its own publication.
