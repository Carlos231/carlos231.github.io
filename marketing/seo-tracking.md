# SEO tracking: Golf Caddie

Working file, never published (`marketing/` is excluded in `_config.yml`). Follows the seo-audit skill's rankings push (`.claude/skills/seo-audit/references/rankings-push.md`): record the starting point, wait 3–4 weeks, then judge. Don't stack changes on a page inside that window.

## Search Console baseline (exported 2026-11-08, last 3 months, web)

Site total: 2 clicks, about 80 impressions. Too thin for striking-distance pushes (the skill's floor is about 100 impressions a month per page). Re-pull on **2026-12-06** and compare.

| Page | Clicks | Impressions | Position | Changed 2026-11-08 |
|---|---|---|---|---|
| /apps/golf-caddie/ | 1 | 10 | 6.2 | Title, meta, hero, "Why I built" section (PR #13) |
| / (home) | 0 | 22 | 7.8 | Meta description, guides index link |
| /guides/how-to-track-putts/ | 0 | 18 | 9.6 | Title: "How to Track Putts in Golf: What Counts \| Golf Caddie" |
| /guides/golf-caddie-vs-18birdies/ | 0 | 14 | 17.3 | Link to the prices guide |
| /guides/golf-scorecard-app-without-subscription/ | 0 | 6 | 17.3 | Links to the prices and Arccos guides |
| /guides/how-to-keep-score-in-golf/ | 1 | 4 | 6.0 | Download box |
| /guides/keep-score-in-golf-with-siri/ | 0 | 4 | 5.3 | Description (147 → 159 characters) |
| /guides/golf-scorecard-app-no-account/ | 0 | 3 | 6.3 | Download box |

Queries with impressions: "carlos app" (4, pos 4.8), "18birdies" (4, pos 6), "how to track putts per round?" (1, pos 8), "does 18birdies cost money" (1, pos 67). Watch "putts per round" and "18birdies cost" next time: if they grow, the putts title and the 18Birdies/prices pages are the candidates.

## Indexing (Search Console, as of 2026-11-08)

- Pages report (data through 2026-10-22): 5 indexed, 3 "Crawled - currently not indexed": the no-account guide, the putts guide (both crawled 2026-10-19), and `sitemap.xml` itself (normal; a sitemap isn't a page). Both guides now have impressions, so they're indexed; the report lags. Validation started.
- Sitemaps: `/sitemap.xml` shows "Sitemap could not be read", last read 2026-10-27, 0 discovered. The live sitemap returns 200, `application/xml`, and is valid XML (checked 2026-11-08). Owner: remove and resubmit it, and test it with URL Inspection → Test live URL. URL Inspection (2026-11-08) shows the sitemap was fetched successfully on 2026-10-30, so the error is likely stale from the 10-27 read. Google also lists `sitemap.xml` as an indexed page; that's harmless, and GitHub Pages can't send the header that would stop it.
- New pages to request indexing for once (after they deploy): golf-caddie-vs-arccos, golf-app-prices-compared, how-to-find-your-club-distances, and the guides index `/apps/golf-caddie/guides/`.

## After the landing redesign (branch `landing-redesign`, 2026-11-14)

Changes that affect measurement: new home page (iPhone stroke counter) and app page (Apple Watch, pay once), a new help page, the without-iPhone guide merged into the without-GPS guide (old URL redirects), trimmed prices and comparison guides, and a second campaign token (`ct=Guides`) on guide pages. This resets the 2026-11-08 baseline for the home and app pages.

**Request indexing once each, after deploy** (URL Inspection, in this order):
1. `https://carlos231.github.io/` (rewritten)
2. `https://carlos231.github.io/apps/golf-caddie/` (rewritten)
3. `https://carlos231.github.io/apps/golf-caddie/guides/apple-watch-golf-scorecard-without-gps/` (now holds the merged content)
4. `https://carlos231.github.io/apps/golf-caddie/help/` (new)
5. `https://carlos231.github.io/apps/golf-caddie/guides/golf-app-prices-compared/` (trimmed)

Also inspect the old URL `/apps/golf-caddie/guides/apple-watch-golf-without-iphone/` once, to confirm Google sees the redirect and canonical.

**Measure for 4 to 8 weeks** (check every two weeks; first check 2026-11-28, decide on 2026-12-12 to 2027-01-09):

| What | Where | Baseline (2026-11-08 to 11-14) | Looking for |
|---|---|---|---|
| Pages indexed vs "Crawled - currently not indexed" | Search Console → Indexing → Pages, or URL Inspection per page | Owner: most pages not indexed. 2026-11-30 (URL Inspection API): 18 of 24 sitemap URLs indexed, 5 unknown to Google, 1 crawled but not indexed | Indexed count rising; the five URLs above indexed |
| Impressions and clicks per page | Search Console → Performance → Pages | About 80 impressions and 2 clicks in 3 months | Home page showing for "stroke counter" and "putt counter" queries; app page for "scorecard" and "apple watch" queries, without the two swapping |
| Taps on App Store links per page | GoatCounter events (`app-store-*`), once `goatcounter_code` is set | None (no analytics before) | Which page and which button placement gets taps; tap rate per page view |
| Downloads from the site | App Store Connect → Analytics → Acquisition → Campaigns (`Website`, `Guides`) | "Not Enough Data" | Either campaign passing Apple's 5-download threshold |
| Product page conversion | App Store Connect → Analytics → Acquisition | Figures for the period shared 2026-11-08 are in `marketing/private/app-store-connect.md` (never committed) | Conversion holding or rising as site traffic grows |
| Referring sites | Search Console → Links; GoatCounter referrers | App Store listing only | Each directory or forum post that sends a visitor |

Decision rule: if indexed pages have not grown by the 8-week mark, the cause is authority, not content. Stop editing pages and put all effort into links.

## New guides, 2026-11-16 (branch `rules-and-new-guides`)

Three new pages: Lock Screen scoring, 9-hole rounds, and Golf Caddie vs Hole19. After deploy, request indexing once each:
1. `https://carlos231.github.io/apps/golf-caddie/guides/golf-scorecard-lock-screen/`
2. `https://carlos231.github.io/apps/golf-caddie/guides/golf-scorecard-app-9-holes/`
3. `https://carlos231.github.io/apps/golf-caddie/guides/golf-caddie-vs-hole19/`

Owner's read on 2026-11-16: clearly more search and site activity. The figures they pasted that day are below. In GoatCounter, watch `app-store-guide-inline` and `app-store-guide-bottom` taps on the three new pages against their page views.

### Starting figures (pasted by the owner, 2026-11-16)

**GoatCounter** (live since 2026-11-15; about two days of data): 10 counted items = 7 page views + 3 download taps.

| Item | Count |
|---|---|
| `app-store-guide-inline` taps (the inline download box in guides; one came from the no-account guide) | 3 |
| /apps/golf-caddie/guides/golf-scorecard-app-no-account/ | 2 views |
| Home, club distances, 18Birdies, no-subscription, keep-score guides | 1 view each |

Referrers: Google 4, unknown 6 (taps are counted without a referrer). Devices: iOS 4, macOS 3, Windows 1, Linux 1. Countries: France 3, Austria 2, Canada 2, United Kingdom 1, United States 1. Too few to draw a rate from, but the inline box is being tapped and no bottom-badge taps showed yet.

**Search Console** (2026-11-13 to 11-14 only, so mostly from before the redesign went live late on 11-14; top 10 of 18 queries):

| Query | Impressions | Position |
|---|---|---|
| what features justify paying for a premium golf scoring app? | 23 | 4.0 |
| caddie hq alternatives | 8 | 9.3 |
| scoring zone alternatives | 5 | 7.2 |
| arccos alternative | 3 | 36.0 |
| which golf apps offer statistics on approach shots and putting? pricing | 2 | 7.5 |
| which golf apps offer advanced statistics without extra hardware? | 2 | 10.5 |
| which golf apps let me try advanced features before subscribing? | 1 | 1.0 |
| apple watch golf app | 1 | 2.0 |

No clicks on these queries in that window. Notes for the 11-28 check:
- The long question-style queries read like the follow-up searches AI answers run. The site shows for them because the guides answer questions under question headings.
- "what features justify paying for a premium golf scoring app?" at position 4 with 23 impressions is the first striking-distance query with real volume. Find which page ranks (Performance → Pages with that query filtered) before changing anything; the no-subscription guide's "When is a golf app subscription worth paying for?" section is the likely one.
- "caddie hq alternatives" and "scoring zone alternatives" are searches for alternatives to other apps. Check what those apps are before adding either as a topic.

## Progress check, 2026-11-30 (planned for 11-28)

Search Console data now comes from StoRank (`../storank`): `seo-collect` and `seo-brief` for the site `golf-caddie-site`, with the service account key loaded as in its `scripts/weekly.sh`. The brief is `../storank/reports/seo-brief-golf-caddie-site.md`, and StoRank's `seo-weekly` skill decides the fixes (report: `../storank/reports/seo-golf-caddie-site-2026-11-30.md`). The two-week tables below come from the same Search Console property; indexing is from URL Inspection. GoatCounter is private, so its numbers still come from the owner.

**StoRank brief (28 days to 2026-11-27):** 17 clicks, 1,614 impressions, average position 10.7, 72 queries in the top 10 (2026-11-17 brief: 4 clicks, 374 impressions, 18 queries in the top 10).

**Totals:** Nov 15–29: **1,627 impressions, 19 clicks**. Nov 1–14: 338 impressions, 3 clicks. Daily impressions went from 3–23 in early November to 155–197 a day on Nov 26–29. Devices: mobile 1,016, desktop 586, tablet 25. Countries: US 945, Canada 99, UK 87, Australia 77.

| Page (Nov 15–29) | Impressions | Clicks | Position | Nov 1–14 |
|---|---|---|---|---|
| /guides/golf-app-prices-compared/ | 659 | 8 | 7.4 | 193 / 0 |
| /guides/golf-scorecard-circles-and-squares/ (live 11-25) | 249 | 3 | 4.6 | new |
| /guides/golf-caddie-vs-18birdies/ | 154 | 1 | 8.6 | 48 / 0 |
| /guides/golf-caddie-vs-hole19/ (live 11-17) | 131 | 1 | 6.8 | new |
| /guides/golf-caddie-vs-arccos/ | 110 | 0 | 9.6 | 19 / 0 |
| /guides/how-to-track-putts/ | 64 | 0 | 10.3 | 32 / 1 |
| /guides/golf-caddie-vs-thegrint/ | 53 | 1 | 9.0 | 0 |
| /guides/how-to-find-your-club-distances/ | 51 | 0 | 24.6 | 4 / 0 |
| /guides/export-golf-scores-spreadsheet/ (live 11-25) | 40 | 0 | 12.8 | new |
| / (home) | 32 | 0 | 5.1 | 7 / 0 |
| Lock Screen, no subscription, 9 holes, Golfshot, no account, Siri, keep score | 1–23 each | 0–2 each | 5–10 | |
| /apps/golf-caddie/ (app page) | 0 | 0 | | 4 / 0 |

**The premium query:** "what features justify paying for a premium golf scoring app?" ranks on the **prices guide**: 33 impressions at position 4.6, plus 4 more for the "in 2026" variant at 3.8, 0 clicks. The same page sits at position 1 for "which golf apps let me try advanced features before subscribing?" (5 impressions). Starting point: page 659 impressions, 8 clicks, position 7.4 (Nov 15–29); StoRank's 28-day figures: 768 impressions, 0.8% CTR at position 7. StoRank's `seo-weekly` flagged it as both striking distance and under-earning, so on 2026-11-30 its title, meta description, and answer box changed (logged as pending in StoRank). StoRank's 2026-11-30 run also changed the titles and meta descriptions of the 18Birdies and Hole19 comparisons. Judge all three from the StoRank brief on about 2026-12-28.

**Other queries worth watching:** 18Birdies cost searches ("18birdies cost", "how much is 18 birdies premium", "18birdies free vs premium", "18birdies price" with 1 click) land on the prices guide rather than the 18Birdies comparison. Watch for the two pages swapping; if they do, add a short price answer near the top of the 18Birdies page that links to the prices guide. "arccos alternative" sits at position 19, "thegrint alternative" at 7. "caddie hq alternatives" (22 impressions, position 7.2) and "golf streaming platforms" are off-topic matches.

**Indexing (URL Inspection API, 2026-11-30):** 18 of 24 sitemap URLs indexed.
- Never crawled ("URL is unknown to Google"): `/apps/golf-caddie/help/`, `/apps/golf-caddie/guides/`, `/guides/apple-watch-golf-scorecard-without-gps/` (holds the merged without-iPhone content), `/guides/apple-watch-battery-golf-round/`, `/guides/apple-watch-golf-workout/`.
- Crawled, not indexed: `/guides/golf-scorecard-app-no-account/` (last crawl 2026-10-30).
- Indexed but stale: the app page `/apps/golf-caddie/` was last crawled 2026-10-28, before the redesign, which fits its zero impressions. Home last crawled 2026-11-15.
- Sitemap: submitted 2026-11-09 and still **pending** three weeks later (0 errors). The live sitemap lists all 24 URLs. Google has been finding pages through links only.

**Owner actions from this check:** resubmit the sitemap (Search Console → Sitemaps), then request indexing once each, in this order: the app page, the without-GPS guide, the guides index, the help page, the workout guide, the battery guide, the no-account guide. Request the three 2026-11-30 guides after they deploy.

**Read:** impressions grew about five times after the redesign and new pages, but mostly on comparison and cost pages and one scoring-basics guide. The app page and the Apple Watch guides, which carry the strongest download intent, aren't in Google's index yet. Getting them crawled matters more this week than another new page.

## New guides, 2026-11-30 (branch `weekly-2026-11-30`)

Golf Caddie vs Birdie, golf scorecard app with no ads, and Golf Caddie vs Golf Pad. After deploy, request indexing once each:
1. `https://carlos231.github.io/apps/golf-caddie/guides/golf-caddie-vs-birdie/`
2. `https://carlos231.github.io/apps/golf-caddie/guides/golf-scorecard-app-no-ads/`
3. `https://carlos231.github.io/apps/golf-caddie/guides/golf-caddie-vs-golf-pad/`

Search Console limits indexing requests per day. Do the seven above first; if it says you've reached the quota, do these three the next day.

## Weekly check, 2026-12-07 (StoRank brief)

**28 days to 2026-12-04:** 30 clicks, 2,880 impressions, 102 queries in the top 10 (2026-11-30: 17, 1,614, 72). Top pages: prices guide 1,013 impressions / 10 clicks; circles and squares 669 / 8; vs 18Birdies 238; vs Hole19 178; vs Arccos 174; putts 109.

**Indexing:** after the owner resubmitted the sitemap and requested indexing, pages Google hadn't seen on 2026-11-30 now get impressions: the app page (7), help page (7), guides index (6), vs Golf Pad (41), no ads (8), vs Birdie (6).

**Fixes (StoRank `seo-weekly`, logged as pending):** Arccos title, putts title. The circles-and-squares title and meta change was held on 2026-12-07 (owner, following Fable's 3-4 week rule: the page went live 2026-11-24). Re-propose it around 2026-12-22 with that week's numbers. Proposed then: title "Golf Scorecard Circles and Squares: Every Mark", and a description that promises the par 3/4/5 chart instead of giving the whole answer. The 2026-11-30 fixes (prices, 18Birdies, Hole19) are linked to PR #19 but stay "pending" until `gh` is installed for `seo-confirm`. Judge both batches around 2026-12-28 and 2027-01-04.

**New pages (request indexing once after deploy):**
1. `https://carlos231.github.io/apps/golf-caddie/guides/golf-caddie-vs-swingu/`
2. `https://carlos231.github.io/apps/golf-caddie/guides/stableford-scoring-explained/`
3. `https://carlos231.github.io/apps/golf-caddie/guides/what-is-a-good-golf-score/`

## GoatCounter, Nov 15 – Dec 7 (owner's export, read 2026-12-07)

64 page views and 7 App Store taps (about 1 in 9). Taps: `app-store-guide-inline` 5, `app-store-guide-bottom` 2; none from the home or app page (6 views between them). Referrers: Google 40, direct or unknown 20, chatgpt.com 2 (home and app page). Top pages: prices guide 15, circles and squares 15, 9 holes 4.

**Event names changed 2026-12-07:** every App Store button now sends `app-store-<placement><page url>`, e.g. `app-store-guide-inline/apps/golf-caddie/guides/golf-scorecard-app-no-account/`, because GoatCounter keeps one title per event name and couldn't say which page a tap came from. Taps before the change sit under the old names. From the next export, rank pages and page types (comparison, how-to, scoring basics) by taps per view; that's the signal closest to downloads. App Store Connect campaigns and Web Referrer still show 0 (under Apple's 5-download threshold).

## Weekly check, 2026-12-14 (StoRank brief)

**28 days to 2026-12-11:** 37 clicks, 3,794 impressions, 114 queries in the top 10 (2026-12-07: 30, 2,880, 102). Average position 14.3 as new pages start low.

**Early reads on shipped fixes (windows still include pre-change days):** prices guide 6 → 13 clicks, 768 → 1,035 impressions since its 2026-12-01 change; 18Birdies 1 → 2 clicks; Arccos 1 → 2 clicks, and "arccos alternative" moved from position 36 to 15. Judge on the planned dates.

**No StoRank fixes this week:** every under-earning page was changed within 21 days (Fable's guide). Circles and squares stays held; re-propose on 2026-12-22.

**SEO checks failed on 2026-12-08:** lychee flagged the USGA statistics link in the good-golf-score guide (usga.org returns 403 to bots; the page works in a browser). Proposed fix: exclude `^https://www\.usga\.org/` in `lychee.toml`, as is done for the App Store. CI config, so it waits for the owner's OK.

**New pages (request indexing once after deploy):**
1. `https://carlos231.github.io/apps/golf-caddie/guides/golf-caddie-vs-golf-gamebook/`
2. `https://carlos231.github.io/apps/golf-caddie/guides/lost-ball-out-of-bounds-score/`

## Weekly check, 2026-12-21 (StoRank brief and GoatCounter)

**28 days to 2026-12-18:** 30 clicks, 4,194 impressions, average position 20.7, 100 queries in the top 10 (2026-12-14: 37, 3,794, 14.3, 114). First weekly drop in clicks. The prices guide lost 4 of the 7 (13 → 9; 1,035 → 806 impressions, position 7.7 → 8.5). The average position is pulled down by the new Stableford page (203 impressions at position 42.4).

**Shipped fixes so far (windows still include pre-change days):** prices guide 6 → 9 clicks since 2026-12-01; Arccos 1 → 3 clicks since 2026-12-08; 18Birdies 1 → 1; Hole19 1 → 0; putts 1 → 0. Judge them on 2027-01-04, not 2026-12-28: Google's December core update ran from Dec 2 to Dec 18 (see the audit below).

**No StoRank fixes this week.** Every under-earning page but two was changed within 21 days. Club distances is at position 21, where a title change won't help much. Circles and squares (1,206 impressions, 10 clicks, position 5.4, CTR 0.8%) stays as it is.

**Circles and squares: held on the data (owner, 2026-12-21: follow the skills and the data).** StoRank flags it as under-earning, but only 41 of its 1,206 impressions have a visible query in the brief's top 250. 28 of those are "what circles are drawn on the score sheet at the end of a set", which reads like another sport. The page's own query, "golf scorecard circles and squares", has 4 impressions at position 4. That's too little to say which wording would win the click, and the current title already leads with the query. Re-check with the 2026-12-28 brief. Before any rewrite, look at the live results page first, as `title-tags.md` says, and change only the title and description.

**GoatCounter, Dec 7 to Dec 19 (owner's export, 2026-12-21):** 34 page views and 1 App Store tap, from the pricing section of the app page (3 views). No taps from guides (27 views). Nov 15 to Dec 7 was 64 views and 7 taps. Views by type: comparison and price pages 16, app-choice pages (no account, no ads) 4, scoring basics 4, other how-to 3, home, app, and help 7. Referrers: Google 14, direct or unknown 15, the site's own prices guide 2, Bing, ChatGPT, and aocr.org 1 each. Too few to rank pages by taps; comparison and price pages still bring the most visits.

**SEO checks (2026-12-21):** passed. Lighthouse SEO 100 and accessibility 100 on all three pages; performance 94 to 100 (home 96 → 94); best practices 79 to 82, unchanged.

**New pages (request indexing once after deploy):**
1. `https://carlos231.github.io/apps/golf-caddie/guides/penalty-area-water-hazard-score/`
2. `https://carlos231.github.io/apps/golf-caddie/guides/unplayable-ball-score/`
3. `https://carlos231.github.io/apps/golf-caddie/guides/do-gimmes-count-in-golf/`
4. `https://carlos231.github.io/apps/golf-caddie/guides/golf-caddie-vs-blue-tees/` (high intent: "blue tees subscription cost")

**Older pages to request too (no Google impression in any snapshot since the 2026-11-30 check):**
1. `https://carlos231.github.io/apps/golf-caddie/guides/apple-watch-golf-scorecard-without-gps/`
2. `https://carlos231.github.io/apps/golf-caddie/guides/apple-watch-golf-workout/`
3. `https://carlos231.github.io/apps/golf-caddie/guides/apple-watch-battery-golf-round/`

## Process change, 2026-12-21: downloads, not traffic (owner decision)

**Why (Search Console page data via StoRank; 28-day windows, page-level sums):**

| Page type | To 2026-11-27: impressions / clicks | To 2026-12-18: impressions / clicks | Share of impressions |
|---|---|---|---|
| Comparison and prices | 1,207 / 9 | 1,890 / 13 | 74% → 45% |
| App features (Watch, Siri, no account, no ads, 9 holes, Lock Screen) | 86 / 6 | 140 / 3 | 5% → 3% |
| General golf | 292 / 2 | 2,079 / 12 | 18% → 49% |
| Home, app, help, guides index | 40 / 0 | 111 / 2 | 2% → 3% |

GoatCounter since Nov 15: about 98 page views and 8 App Store taps.

**What changed:** at least three new pages a week stay (owner), but high-intent topics go first, with at most two comparisons a week so they don't become look-alikes. The weekly report leads with App Store taps and high-intent clicks. Four comparison topics were added to the backlog to keep the queue full.

**Judge it** on 2027-01-18 (four weeks): App Store taps, taps per view, and clicks on comparison, price, feature, home, and app pages against this table. The 8-week indexing decision (about 2027-01-09) still applies.

## Audit, 2026-12-21: are high-intent pages on track?

Checked against `fable-guide.md`, the seo-audit and ai-seo skills, StoRank's four snapshots, the GoatCounter export, and `marketing/tools/`.

**Not yet.** The pages are sound, but high-intent pages lost visibility, three Apple Watch guides don't show in Google, most visitors can't install from the device they're on, and Fable's two biggest levers (App Store listing, links) haven't started.

| Single weeks (worked out from StoRank's overlapping 28-day windows, so approximate) | Nov 14–20 | Nov 21–27 | Nov 28–Dec 4 | Dec 5–11 | Dec 12–18 |
|---|---|---|---|---|---|
| Comparison and price impressions | 517 | 505 | 561 | 480 | 344 |
| App-feature impressions | 40 | 21 | 62 | 39 | 18 |
| General golf impressions | 28 | 219 | 686 | 568 | 606 |
| Clicks, whole site | 10 | 4 | 15 | 8 | 3 |

- **Google updates overlap almost all of this** (Google's status log, read 2026-12-21): core updates Nov 10–24 and Dec 2–18, spam update Dec 8–9. A January 2027 core update is announced without a date. Google advises waiting a full week after a core update ends before judging. First clean week: Dec 19–25. The 2027-01-04 run is the first with two clean weeks, so judge the title tests then. If the January update is running on 2027-01-18, move that review to a week after it ends.
- **No sign the pages got worse.** For the 66 app-related searches visible in all of the last three windows, the average position held (16.1, 15.6, 15.3). Page averages fell (prices guide 7.0 → 8.5, Hole19 6.7 → 8.3), most likely because the pages now show for more searches. Only 14% of impressions name their search, so this is a partial view. No rewrites on this evidence.
- **Improving:** the app page went from position 14.9 to 9.3 and from 7 to 40 impressions (windows ending Dec 4 and Dec 18). Pages with impressions: 19 → 27 since the 2026-11-30 check.
- **Devices, Dec 7–19:** 26 of 34 page views weren't on an iPhone (Windows 11, macOS 8, Linux 5, Android 2; a few may be bots), and 14 of the 16 comparison and price views were on computers. The only tap came from an iPhone. Guides give computer visitors a button but no QR code.
- **First App Store button on a phone:** 1,945 to 3,224 px down on the eight guides measured (2.3 to 3.8 screens). The inline box earned 5 of the 7 taps from Nov 15 to Dec 7, so the Blue Tees guide puts it right under the price table (1,554 px), as the prices and Arccos guides do.
- **Passed:** `check-site.py` (0 failures), no look-alike guides (most alike pair 21%), one badge at most per page, two campaign tokens, no rating schema, every live sitemap page returns 200, AI crawlers allowed.
- **Small, not done:** StoRank's page checks stop at 25 sitemap URLs, so they skip the newest pages (`check-site.py` covers them). The sitemap also lists Google's verification file, which is harmless.

**Proposed, waiting on the owner's OK:** show the App Store QR code (Guides link) in the guide download box on computers. Phones wouldn't change. Judge by App Store Connect downloads for the Guides campaign, since scans don't reach GoatCounter. **Owner, 2026-12-28: not now.**

## Weekly check, 2026-12-28 (StoRank brief and GoatCounter)

**High-intent pages lost share and clicks for the second run in a row,** so all three pages this week are high-intent. Comparison and price pages went from 45% to 40% of impressions and from 13 to 11 clicks in 28 days.

**Intent scorecard** (28-day windows, page-level sums; impressions / clicks / share of impressions):

| Snapshot | Comparison and prices | App features | General golf | Home, app, help, index | Total |
|---|---|---|---|---|---|
| 2026-11-30 | 1,207 / 9 / 74% | 86 / 6 / 5% | 292 / 2 / 18% | 40 / 0 / 2% | 1,625 / 17 |
| 2026-12-07 | 1,754 / 14 / 60% | 135 / 7 / 5% | 956 / 9 / 33% | 56 / 0 / 2% | 2,901 / 30 |
| 2026-12-14 | 2,063 / 19 / 54% | 162 / 6 / 4% | 1,501 / 11 / 39% | 91 / 1 / 2% | 3,817 / 37 |
| 2026-12-21 | 1,890 / 13 / 45% | 140 / 3 / 3% | 2,079 / 12 / 49% | 111 / 2 / 3% | 4,220 / 30 |
| 2026-12-28 | 2,051 / 11 / 40% | 147 / 2 / 3% | 2,766 / 13 / 55% | 101 / 2 / 2% | 5,065 / 28 |

- **The latest single week looks better on impressions, not on clicks.** Dec 19 to 25, the first week after Google's December core update, comes out at about 666 comparison and price impressions (344 the week before) and about 2 clicks for the whole site (3 the week before). That's the same rough method as the 2026-12-21 audit table. The Blue Tees guide (live 12-22) supplied 277 of the 666, and it's a holiday week, so don't read a trend into it.
- **Blue Tees guide:** 277 impressions at position 7.1 in its first four days, 0 clicks. It already shows for "blue tees subscription cost" (19 impressions, position 12.8) and "blue tees membership cost" (12, position 7.7). Leave it alone until at least 2027-01-11 (21-day rule).

**GoatCounter, Dec 20 to 28 (owner's export, 2026-12-28):** 8 page views and 1 App Store tap, from the inline box on the prices guide, on a Mac. Views / taps by type: comparison and prices 2 / 1, app features 1 / 0, general golf 3 / 0, home 2 / 0. Referrers: Google 5, direct 2, ChatGPT 1. Since Nov 15: 106 views, 9 taps. Traffic is still too small to rank pages by taps.

**28 days to 2026-12-25 (StoRank):** 28 clicks, 5,035 impressions, average position 19.9, 96 queries in the top 10 (2026-12-21: 30, 4,194, 20.7, 100). 31 pages get impressions; 18 of 24 were indexed on 2026-11-30, so the 8-week decision (about 2027-01-09) is heading the right way.

**Shipped fixes, early reads only (judge on 2027-01-04):** prices guide 6 → 7 clicks, impressions 768 → 676, position 7 → 9; Arccos 1 → 3 clicks, position 9.6 → 8.2; 18Birdies 1 → 1; Hole19 1 → 0, impressions 110 → 190; putts 1 → 0, position 9.1 → 6. Google's log (read 2026-12-28): the December core update ended on 2026-12-18, and the January 2027 one is announced but hasn't started.

**No StoRank fixes this week.** Every under-earning page was changed within 21 days, is waiting for the 2027-01-04 read, or is held.
- **Circles and squares: still held.** 43 of its 1,304 impressions have a visible query, and about 30 of those are the unrelated "end of a set" search. Its own query has 3 impressions, at position 5. It's also a low-intent page.
- **Golf Pad: propose a title about cost on about 2027-01-11** (the page was touched on 2026-12-21). It shows for "golf pad premium cost" (8 impressions, position 5.8), "how much is golf pad premium" (8, 11.0), "is golf pad free" (8, 9.8), "golf pad cost" (4, 5.5), and "golf pad free vs premium" (3, 8.3), all without a click. Before: "Golf Pad Alternative: No Ads, No Subscription | Golf Caddie". Possible after: "Golf Pad Premium Cost: Is Free Enough to Score? | Golf Caddie". Re-check the price first: Golf Pad's FAQ now says $39.99 a year, and our guide says $29.99 to $49.99.

**Not showing in Google at all:** the three Apple Watch guides (without GPS, workout, battery) and Golf Caddie vs Golf GameBook have no impressions in any snapshot. Owner: run URL Inspection on the three Apple Watch guides and note what each one says ("URL is on Google", "Discovered", or "Crawled - currently not indexed"). The answer decides whether they need links or a rewrite.

**First App Store button on a phone:** 1,229 to 1,345 px down on the three new guides (about 1.5 screens), against 1,945 to 3,224 px on the eight older guides measured on 2026-12-21. The box now sits right under the facts table or the first paragraph.

**SEO checks (run of 2026-12-28):** passed. lychee: 1,115 links, 0 errors. Lighthouse performance / accessibility / best practices / SEO: home 100 / 100 / 79 / 100, app page 100 / 100 / 79 / 100, privacy 100 / 100 / 82 / 100.

**Owner decisions, 2026-12-28:** no QR code in the guide download box for now. The App Store listing and the first link are both still not started.

**New pages (request indexing once after deploy):**
1. `https://carlos231.github.io/apps/golf-caddie/guides/golf-app-apple-watch-se/`
2. `https://carlos231.github.io/apps/golf-caddie/guides/offline-golf-scorecard-app/`
3. `https://carlos231.github.io/apps/golf-caddie/guides/ghin-app-cost/`
