---
name: site-health
description: Report a site's health from its latest SEO audit, for reseller and admin accounts - the score out of 100, each area's score, the problems to fix first and the pages they affect, the checks that could not be measured, and what changed since the previous audit. On a WordPress site the account manages, offer to fix titles, headings and links, each change shown first and made only after a yes. Use for "how healthy is {domain}", "site health report for {domain}", "what should I fix first on {domain}", "what changed since the last audit of {domain}", "which critical problems does {domain} have".
---

# Site health

The report reads the latest SEO audit of a domain. An audit runs after each crawl of the site; nothing here starts one. Every tool here reads, except `wordpress_write`, which sends only a fix the person has approved. For one page, use the page-report skill.

## Check the account first

1. Call `whoami()`. When `role` is `account`, say that site health is available to reseller and admin accounts, offer the site-status overview instead, and stop: call no audit tool.
2. Use the domain name exactly as `domains()` lists it; for a partial name, call `domains(search)`.

## Write the report

Call `site_health(domain)`, `findings(domain)` and `health_history(domain)`, then write five sections in this order:

1. **Summary.** The score out of 100, problems by severity, pages checked, the date the audit finished, and what could not be measured.
2. **Scorecard.** One row per area: its score, then its passed, warned, failed and not measured checks.
3. **Top fixes.** The first five failed or warned findings that are not advisory, each with its pages, what was seen there and the fix.
4. **Action list.** The rest of that page of findings, most urgent first. Findings come 20 a page: offer the next page (`findings(domain, page=2)`) or a filter (`findings(domain, severity="critical")`, `findings(domain, package="technical")`) instead of listing everything.
5. **Since last run.** Checks that appeared, were resolved or changed, from `since_previous`. For "what changed" alone, call only `health_history(domain)`.

## Ground every number

- Every number names the tool it came from and the date it covers: "72 of 100 (site_health, audit finished 2026-11-28)". The audit's date is `finished_at`; page findings show the site as crawled on `evidence_from`.
- A figure you work out yourself says so: "up 6 points, derived from the two latest scores in health_history".
- No number appears that no tool returned. A null or missing field is not known yet: say so, never estimate.
- Your own reading of a page is marked as yours, apart from the audit's findings and score.

## Read the answers

- **Score.** Each area scores 0 to 100; the overall score averages the areas that could be measured. Bigger problems weigh more, a warning counts half, and one critical failure caps its area at 40. An area without a score could not be measured. A score is a summary: the findings say what to do.
- **Counts.** `problems_by_severity` counts checks that failed or warned, not pages. A finding's `page_count` is every page it affects; `pages` lists up to 50, each with what was seen there.
- **Result.** `fail` is a problem. `warn` is worth fixing but less serious or less certain.
- **Not measured.** The audit could not get what the check needs, and `reason` says why. Word it as unknown: never as passed, never as a problem. It does not lower the score. Some reasons clear after the next crawl and audit; others, such as a site not in English or larger than the audit reads, stay not measured by design. A firewall turning the audit away is no problem for Google.
- **Advisory.** A finding with `advisory: true` is a judgement call left out of the score: offer it as a suggestion, never as an error.
- **Basis.** `convention` is common practice Google does not state: present it as a recommendation. A `google` finding lists Google's own pages in `sources`, for "says who?".
- **Pages not seen.** `pages_not_seen` counts stored pages the last crawl missed; the audit left them out.
- **Since last run.** Empty after the first audit. When `check_list_changed` is true, a new finding may come from a changed check rather than a change to the site. Pages added and removed are compared within the 50 each audit lists, so when `page_count` is over 50, a page that left the list is not proof of a fix.
- **Names.** Name each check by its title, never by its number alone.

## Offer fixes on WordPress

Offer a fix only where `wordpress_sites(search)` lists the domain and `wordpress_routes(domain, connection_id)` opens content, and only for findings one field fixes:

| Finding | What changes |
|---|---|
| Title missing, a placeholder, duplicated or too long | the page's or post's `title` |
| No main heading, several, or heading levels skipped | the headings in its `content` |
| Broken internal link, empty anchor text | the link or image description in its `content` |
| Description missing or duplicated | an SEO plugin field in `meta`, only where the item shows one |

1. Take the `connection_id` of the domain's wordpress connection from `site_connection(domain)`, then find the item: `wordpress_get(domain, connection_id, "pages", {"slug": "...", "_fields": "id,title,link"})`, or `posts`.
2. Read it with `{"context": "edit"}`. Show the site, the route, and each field's current and new value.
3. Send `wordpress_write(...)` only after a clear yes to that exact change, one change at a time, then read it back.
4. Say the audit shows the fix after the next crawl, not at once.

When the title the audit saw (`page_report(domain, url)`) differs from the WordPress title, a theme or SEO plugin builds it: say the change may not reach the title Google sees. Every other finding keeps its plain-words fix.

## When a tool refuses

| The answer says | Tell the person |
|---|---|
| Site health is available to reseller and admin accounts | Say so and stop; the site-status skill covers how the site is doing |
| No audit has run for {domain} yet | Nothing to report yet: one runs after the next crawl of the site. Give no score or estimate |
| The domain was not found among the domains you can reach | The account cannot see it, or the name is not exact. Offer `domains(search)` |
| Your sign-in has expired or was ended | Reconnect the SEO Toolkit connector, then ask again |
| Too many requests this minute | Wait the number of seconds it gives, then try once more |
| The service is unavailable right now | Try again in a minute; if it keeps happening, contact the provider |

## Never

- Call a not measured check passed, or leave it out of the summary.
- Give a number without its tool and date, or one no tool returned.
- Send a change the person has not approved in this conversation, or say a fix has raised the score before the next audit.
