# SEO Toolkit for Claude

| Plugin | Install it to |
|---|---|
| `reports` | Ask how your sites are doing: package, articles, keywords, rankings and connection health. Reseller and admin accounts also get site health from the latest SEO audit: the score and area scores, the problems to fix first, what changed since the last audit, and the problems on one page |
| `wordpress` | Edit a WordPress site you manage: pages, posts, menus, media (with uploads) and settings; fix its Site health findings |
| `site-setup` | Set up a WordPress site's publishing (admin accounts); show your articles under your own site's address, and check that it works |
| `content` | Let Claude work the article, keyword research and assistant audit jobs waiting on the sites you can edit: it writes each stage, fixes what the checks find, and stops where a stage waits for your review in the dashboard. Jobs open only on sites your provider has set up for them |

Each plugin brings the same connector, so you sign in once whichever plugins you install.

## Claude desktop or Claude on the web

1. Open the plugin settings and add the marketplace `seo-toolkit-hq/seo-toolkit`.
2. Install the plugins you need.
3. Sign in with your dashboard account when Claude asks.

## Claude Code

```
claude plugin marketplace add seo-toolkit-hq/seo-toolkit
claude plugin install reports@seo-toolkit
claude plugin install wordpress@seo-toolkit
claude plugin install site-setup@seo-toolkit
claude plugin install content@seo-toolkit
```

Then sign in with your dashboard account when Claude asks.

## Connector only

Add a custom connector with the address `https://seo-toolkit.imagehosting.space/mcp` and sign in. You get the tools without the plugins' guidance.
