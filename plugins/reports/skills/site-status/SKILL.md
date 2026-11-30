---
name: site-status
description: Answer how a site is doing from the signed-in account's own data - its package and weekly article allowance, the articles and FAQ pages written for it, its keywords, its search rankings, and whether its site connection is healthy. Use for "how is {domain} doing", "which articles went live on {domain} this month", "how does {domain} rank", "which keywords does {domain} have", "is {domain} connected", "which domains can I see". Reads only.
---

# Site status

Every tool here reads. Nothing on the site or the account changes, so no confirmation is needed.

## Find the domain

- Use each domain name exactly as `domains()` lists it. When the person gives a partial name, call `domains(search)` and pick the match, or ask when there are several.
- `more: true` in the answer means another page follows: call `domains(search, page)` with the next page.
- `whoami()` says who is signed in, whether the account is an admin, a reseller or an account, and how many domains it can read and manage. Call it when the person asks about their own access.

## Which tool answers what

| The person asks | Call |
|---|---|
| Which domains can I see? | `domains()` |
| What is my package, my status, my weekly allowance? | `domain_overview(domain)` |
| Which articles were written or published? | `articles(domain)`, 20 a page |
| Which FAQ pages? | `articles(domain, kind="faqs")` |
| Which keywords, and is each one covered? | `keywords(domain)` |
| How do we rank? | `rankings(domain)` for the latest report |
| How did we rank on an earlier date? | `rankings(domain)`, then `rankings(domain, report_id)` with an id from `other_reports` |
| Is the site connected, is it healthy? | `site_connection(domain)` |
| Do my articles show on my own address right now? | `hosted_check(domain)`; the site-setup plugin explains each failure |

For "how is {domain} doing", combine four calls: `domain_overview(domain)`, the first page of `articles(domain)`, `rankings(domain)` and `site_connection(domain)`. Answer in this order: status and package, articles published lately, ranking highlights, connection health. Keep it to a short summary and offer the detail.

## Reading the answers

- **Articles.** `status` is published, scheduled, draft, pending review, private, ready to publish or in the trash. `address` is the live page. `total` counts every item, not only this page.
- **Keywords.** `role` is main, supporting or group member; a supporting keyword or group member names its `main_keyword`. `state` is live, being written, waiting to be written, paused, unpublished or points to another page. `article_topics` are the topics lined up for new articles, marked written or not written yet.
- **Rankings.** `position` 1 is the top result, so a lower number is better. `change` is the movement since the previous report: a positive number moved up, a negative one moved down. `map_pack` holds map positions; `features` lists AI overviews, images and other placements. `next_report_date` says when the next report runs.
- **Connection.** `health` is healthy, failing or not checked yet. A failing connection carries `problem` in plain words: quote it, then suggest the fix it implies. `connection_id` is what the WordPress plugin needs.

Report numbers exactly as the tools give them. When a field is empty, say it is not known yet rather than guessing.

## When a tool refuses

| The answer says | Tell the person |
|---|---|
| The domain was not found among the domains you can reach | The account cannot see that domain, or the name is not exact. Offer `domains(search)` |
| Your sign-in has expired or was ended | Reconnect the SEO Toolkit connector, then ask again |
| Too many requests this minute | Wait the number of seconds it gives, then try once more |
| The service is unavailable right now | Try again in a minute; if it keeps happening, contact the provider |

## Never

- Promise a change from this skill: it only reads. For edits to a WordPress site, the wordpress plugin does that.
- Fill a gap with an estimate or a number from memory.
- Compare one account's domains with domains it cannot see.
