# Fable's guide

Working file, never published (`marketing/` is excluded in `_config.yml`).

These are the rules and priorities set by Claude Fable 5.2 (`claude-fable-5-2`). Fable ran the site audit on 2026-11-14, built the landing redesign on 2026-11-14 and 2026-11-15, and wrote the page rules into the repo on 2026-11-16 and 2026-11-17. That work is what improved the site: impressions went from 338 to 1,627 in the two weeks after the redesign, and to 2,880 in 28 days by 2026-12-07.

## Priority (owner decision, 2026-12-07)

1. **Follow this guide.** When it conflicts with another skill or tool (including StoRank's `seo-weekly`, the weekly-marketing skill, or a general SEO recommendation), this guide wins.
2. **Data can change a rule, but only on the record.** A change needs numbers from Search Console (StoRank brief), GoatCounter, or App Store Connect that show the rule is costing downloads. Write the numbers and the change in `marketing/seo-tracking.md`, and get the owner's OK before acting on it.
3. **The owner decides.** Owner decisions recorded since Fable (in `.agents/product-marketing.md` Learnings and `CLAUDE.md`) stand, for example at least three distinct pages a week, highest download intent first, instead of Fable's pause, and the owner doing all commits and PRs.

## Fable's rules

**Downloads come first**
- The App Store listing reaches about 90× more people than the site (App Store impressions against Google impressions in the period checked on 2026-11-14; figures in `marketing/private/`, which is never committed). Listing work (promotional text, keywords, screenshot order, later a preview video) comes before more site work.
- Rank topics by how close the searcher is to downloading: app and feature searches first, informational golf topics last.
- Judge pages by App Store taps per page (GoatCounter), not by traffic alone.

**Positioning**
- Lead with simple scoring (a stroke and putt counter), scoring without the phone in hand (Apple Watch, Siri, Lock Screen), and pay once.
- Battery is not a lead point. No battery claims anywhere except the battery guide until the owner runs a measured test.
- Say each strong point once per page. The product story appears once: the app page's maker section and the two-sentence author box.
- Fable noted that "Golf Caddie" collides with other apps' names and suggested using the full name, "Golf Caddie - Simple Scorecard", consistently. The redesign uses the full name in the data file and schema, and "Golf Caddie" in copy.

**Pages**
- Page jobs don't blur: `/` is the iPhone stroke and putt counter pitch; `/apps/golf-caddie/` is the Apple Watch and pay-once pitch with pricing; `/apps/golf-caddie/help/` is how-to and support.
- One page per search. No look-alike guides. Merge real overlaps into one page and redirect the old URL; keep pages with different intents separate and link across.
- No boilerplate repeated across guides, and no feature lists pasted into comparisons: one sentence and a link to the pricing table.
- Every new page needs something first-hand (a real screenshot, a real quote, a measured test), marked `TODO(owner)` until the owner supplies it. Never invent it.

**Download paths**
- Apple's official badge once per page (minimum 40px high, unmodified); text buttons elsewhere.
- Landing pages: badge above the fold, a product image, the price and privacy line by the badge, a QR code for desktop visitors, and download buttons after the screenshots and after the pricing table.
- Guides: one inline download box after the first section and the badge at the bottom.
- Campaign links: at most two tokens (`Website`, `Guides`) until either passes Apple's 5-download threshold. Same tokens on the Smart App Banner.

**Trust and accessibility**
- The "Data Not Collected" privacy line near the download button, a visible updated date, and real App Store reviews only with the reviewer's permission.
- Text and buttons pass 4.5:1 contrast (the site's green does; the old blue didn't).
- No rating or review schema until real ratings justify it. FAQ markup is harmless but no longer shows in Google (since 2026-05-07).

**Measurement and changes**
- Record a starting point, then wait 3 to 4 weeks after changing a page before judging it or changing it again. Don't stack changes on one page inside that window.
- Check Search Console every two weeks.
- Decision rule: if the indexed page count hasn't grown by the 8-week mark after the redesign (about 2027-01-09), the cause is authority, not content. Stop editing pages and put the effort into links.
- Links are the biggest lever for indexing: one directory listing, forum post, or Reddit reply a week from `marketing/backlink-drafts.md`.

**Facts and process**
- Never invent facts, stats, reviews, or ratings. Mark anything unverified as UNVERIFIED and leave it out of public copy.
- Build, check (`check-site.py`, 0 failures), and screenshot every new or changed page at phone and desktop widths before handing it over.
- Show the owner before → after for any live copy before rewriting it.

## Status of Fable's top 10 fixes (updated 2026-12-28)

| # | Fix | Status |
|---|---|---|
| 1 | App Store listing work (promotional text, keywords, screenshot order, later a preview video) | Open: owner reports not started (2026-12-28). The new promotional text is ready to paste in `marketing/backlink-drafts.md` §1 |
| 2 | Rebuild the app page's first screen | Done 2026-11-14 |
| 3 | Analytics with App Store tap tracking; tag the Smart App Banner | Done; taps tracked per page since 2026-12-07 |
| 4 | Earn links: AlternativeTo and app directories, Reddit, golf forums, GitHub profile | Open: none posted yet (owner, 2026-12-28); start with AlternativeTo, ready to paste in `marketing/backlink-drafts.md` §5 |
| 5 | Stop look-alike guides, merge overlaps, cut boilerplate | Done; the owner replaced the pause with at least three distinct pages a week, highest intent first and at most two comparisons (2026-12-21) |
| 6 | QR code for desktop visitors | Done on the home and app pages; not on guides for now (owner, 2026-12-28) |
| 7 | Separate the home page from the app page | Done |
| 8 | Slim the app page (help to its own page, one Siri list, pricing once) | Done |
| 9 | Trust signals | Partly: privacy line and dates done; review quote waits on the owner's OK |
| 10 | Remove battery-led copy; fix contrast | Contrast done; battery sections removed from the 18Birdies and Golfshot comparisons and the without-GPS guide on 2026-12-07 |

Open owner items from Fable: sharp hero screenshots in Apple device frames, the owner's photo for the app page, the review quote, the screenshots marked `TODO(owner)` in guides, and a measured battery test if battery claims should return.
