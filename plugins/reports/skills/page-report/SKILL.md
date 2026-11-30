---
name: page-report
description: Report on one page of a site from its latest SEO audit, for reseller and admin accounts - the page's status, title, canonicals and main headings as last crawled, the links to and from it, the problems found on it and what was seen there, the checks that may also apply, and the tracked keywords it ranks for. On a WordPress site the account manages, offer to fix its title, headings or links, each change shown first and made only after a yes. Use for "why is my implants page not ranking", "page report for {url}", "what is wrong with the contact page on {domain}", "check {url} on {domain}".
---

# Page report

One page, as the latest SEO audit and the latest ranking report saw it. Every tool here reads, except `wordpress_write`, which sends only a fix the person has approved.

## Check the account first

1. Call `whoami()`. When `role` is `account`, say that page reports are available to reseller and admin accounts, offer the domain's rankings from `rankings(domain)` instead, and stop: call no audit tool.
2. Use the domain name exactly as `domains()` lists it. Pass the page's full address, such as https://{domain}/contact/; www or bare, with or without the trailing slash, all match. For a page named in words, find its address first, or ask.

## Gather

1. `page_report(domain, url)` gives the page as last crawled (`page`), `links_in` and `links_out`, the findings that name it with what was seen there, and `may_also_apply`.
2. `rankings(domain)` gives the tracked keywords. Keep only the rows whose `ranking_page` is this page, ignoring http or https, www and a trailing slash. No matching row means no tracked keyword ranked with this page in that report: say so, and never guess keywords. When `report` is null, the domain has no ranking report yet.
3. Search Console data is not connected to these tools yet, so clicks, impressions and search queries are not available. Say so once; never estimate them.
4. `findings` cannot filter by check: for a finding's fix, page through `findings(domain, severity=..., result=...)` with that finding's severity and result until the item with the same `check_id` turns up.

## Write the report

1. **The page.** Its address, `status_code`, and `final_url` when it redirects; its title, canonicals and main headings; the date it was crawled (`crawled_at`). How many crawled pages link to it (`links_in`) and how many links it holds (`links_out`).
2. **Problems on this page.** Each finding's title, result and severity, what the audit saw here (`detail`), and the fix.
3. **May also apply.** The checks in `may_also_apply` affect more pages than the audit lists (it lists at most 50 per check), so this page may be among them. Word each as "may also apply", never as found here. The list holds check numbers: page through `findings(domain)` until each `check_id` turns up, and name it by that item's title.
4. **Tracked keywords.** Each keyword with its position and change per search engine, and the report's date.
5. **Search Console.** One line: not connected yet.

When `page` is null, no crawl stored the page: say the audit has no facts for it, leave out `links_out` (it reads 0 by default), and check the address with the person. No findings means the audit found nothing wrong here among the checks it could measure. Checks it could not measure are unknown, never passed; `site_health(domain)` lists them.

## Ground every number

- Every number names the tool it came from and the date it covers: "position 4 on Google (rankings, report of 2026-11-24)", "3 pages link here (page_report, crawled 2026-11-27)". Page facts date from `crawled_at`, findings from the audit's `finished_at`.
- A figure you work out yourself says so, and from what.
- No number appears that no tool returned. A null or missing field is not known yet: say so, never estimate.
- Your own reading of the page is marked as yours, apart from the audit's findings.

## Read the answers

- `fail` is a problem; `warn` is worth fixing but less serious or less certain; not measured is unknown.
- In rankings, `position` 1 is the top result, and a positive `change` moved up since the previous report.
- Name each check by its title, never by its number alone.

## Offer fixes on WordPress

Offer a fix only where `wordpress_sites(search)` lists the domain and `wordpress_routes(domain, connection_id)` opens content, and only for these findings: a title that is missing, a placeholder, duplicated or too long, through the page's `title`; a missing or extra main heading, skipped heading levels, a broken link or empty anchor text, through its `content`. Every other finding keeps its plain-words fix.

1. Take the `connection_id` of the domain's wordpress connection from `site_connection(domain)`, then find the page: `wordpress_get(domain, connection_id, "pages", {"slug": "...", "_fields": "id,title,link"})`, or `posts`.
2. Read it with `{"context": "edit"}`. Show the site, the route, and each field's current and new value.
3. Send `wordpress_write(...)` only after a clear yes to that exact change, one change at a time, then read it back.
4. Say the audit shows the fix after the next crawl, not at once.

When the title the audit saw differs from the WordPress title, a theme or SEO plugin builds it: say the change may not reach the title Google sees.

## When a tool refuses

| The answer says | Tell the person |
|---|---|
| Site health is available to reseller and admin accounts | Say page reports are for reseller and admin accounts, and stop |
| No audit has run for {domain} yet | Nothing to report yet: one runs after the next crawl of the site. Rankings still answer |
| The domain was not found among the domains you can reach | The account cannot see it, or the name is not exact. Offer `domains(search)` |
| Your sign-in has expired or was ended | Reconnect the SEO Toolkit connector, then ask again |
| Too many requests this minute | Wait the number of seconds it gives, then try once more |
| The service is unavailable right now | Try again in a minute; if it keeps happening, contact the provider |

## Never

- Present a check from `may_also_apply` as found on this page.
- Give a number without its tool and date, or one no tool returned.
- Send a change the person has not approved in this conversation.
