---
name: check
description: Check now that a site's articles show under its own address, and explain each failure with the fix for the host the site runs on. Takes up to a minute and changes nothing on the site. Use for "check {domain}", "are my articles live on {domain}", "why don't my articles show on {domain}", "I changed the rule, check it again".
---

# Check a site

1. Call `hosted_check(domain)`. It runs fresh on the live site, takes up to a minute, and changes nothing. If it says the domain is not set up for hosted pages, the site-setup connect skill explains the set-up.
2. Read the answer:
   - `healthy` is the overall verdict, and `address` the address that was checked;
   - `checks.site_address`: the site's own address reaches the article server (the rule on the person's host, or their DNS);
   - `checks.article_server`: the article server serves this site.

   Each check carries `passed`, `code`, `explanation` and `answered_by`, the host that answered when it was not the article server (vercel, netlify, cloudflare, aws, google, railway, nginx, apache).
3. Report one line first: "Working", or which check failed and who answered.
4. For each failed check, give the fix for its `code` from `references/codes.md`, for the host in `answered_by`. Quote the matching recipe from the connect skill when the fix is a change to the rule.
5. A check that passed but still has a `code` is a warning: the articles work, and the fix is optional but worth doing.
6. When the person says it is fixed, run the check again. Right after a DNS change, a failure often only means waiting up to an hour for the record to spread: say that instead of asking them to undo it.

An `article_server` failure, or the code `renderer_down`, is on the article server's side. Nothing on the person's site needs to change: try again later, and tell the provider if it lasts.

## Never

- Call a site working without running the check in this conversation.
- Change the person's host or DNS yourself: give them the fix.
- Guess a fix for a code that is not in `references/codes.md`: pass on the `explanation`, and suggest asking the provider.
