# Content backlog: Golf Caddie

Working file, never published (excluded in `_config.yml`). Maintained by the `weekly-marketing` skill.
Scoring (content-strategy skill), each 1–10: customer impact ×0.4, content-market fit ×0.3, search potential ×0.2, resources ×0.1.
Search potential is a judgment call (no paid keyword tools). Re-score once Search Console has impressions data.
**Re-scored 2026-11-30** with Search Console data (Nov 15–29, from StoRank's brief and the same Search Console property; details in `marketing/seo-tracking.md`): comparison and app-cost pages earned most impressions (prices guide 659, vs 18Birdies 154, vs Hole19 131, vs Arccos 110). Feature-search pages rank but get few impressions (Lock Screen 23, no subscription 22, 9 holes 20, no account 8, Siri 7). A scoring-basics guide (circles and squares) got 249 impressions in its first five days. So comparison topics against big apps score higher on search potential, and feature-only topics lower.

**Order rule (owner decision, 2026-11-16):** rank by how close the searcher is to downloading. First, searches for an app or one of its features (Commercial, Comparison, and feature how-tos that only an app can answer). Then informational golf topics, which bring readers but few downloads. Within each group, higher score first. The table is in that order; `#` is a stable topic ID, not the rank. The weekly run drafts at least 3 `open` rows from the top, with at most 2 comparisons (see Publishing).

**Last updated:** 2026-12-28

**Positioning (owner, 2026-11-14):** lead with simple scoring (a stroke and putt counter), scoring without the phone in hand (Apple Watch, Siri, Lock Screen), and pay once. Battery is not a lead point and stays inside the battery guide until there is a measured test. See Differentiation in `.agents/product-marketing.md`.

**Publishing (owner, 2026-12-21):** at least three new pages a week, highest download intent first. At most two are comparisons, so they don't become look-alikes, and general golf topics fill the rest. Each answers a search no existing page answers and is built from the template and checked with `marketing/tools/`. Judge them on App Store taps and high-intent clicks, not impressions: from the window ending 2026-11-27 to the one ending 2026-12-18, general golf pages rose from 18% to 49% of impressions, with no App Store taps from guides Dec 7 to 19. Keep working on links (`marketing/backlink-drafts.md`) every week.

**Keyword map (one page per query):** the home page (`/`) owns "golf stroke counter app", "putt counter", and "golf score tracker for iPhone". The app page (`/apps/golf-caddie/`) owns "simple golf scorecard app" and "golf scorecard app for Apple Watch". The help page owns "Golf Caddie help / how to use". Each guide owns its own target query in the table below; the newest: #35 "golf gamebook alternative", #38 "lost ball penalty golf", #39 "water hazard penalty golf", #40 "unplayable lie options golf", #36 "do gimmes count in golf", #45 "blue tees subscription cost" and "blue tees game app cost", #49 "golf app for apple watch se" (and the same search for every other watch model, Series 3 to Ultra: one page for all of them, never one per model), #50 "offline golf scorecard app" and "golf app without cell service", #42 "ghin app cost" and "is the ghin app free". The prices guide (#19) ranks for "what features justify paying for a premium golf scoring app?" and "which golf apps let me try advanced features before subscribing?", so those questions belong to it; don't start a separate trial or "is premium worth it" page. Don't create a guide targeting a query that's already owned. #3 (best simple scorecard apps) targets the roundup query "best golf scorecard app for apple watch", a different intent; link it to the app page.

## Backlog

| # | Topic | Target query | Intent | Angle (what we add) | Score | Status | Page |
|---|---|---|---|---|---|---|---|
| 54 | Digital golf scorecard: paper, phone, or watch | digital golf scorecard | Commercial | The same hole kept three ways, what you still have a month later with each, and when a paper card is still required. Results today argue about club competitions or sell tournament software; none help a golfer choose for a normal round | 7.7 | open | /apps/golf-caddie/guides/digital-golf-scorecard/ |
| 3 | Best simple golf scorecard apps for Apple Watch (2026) | best golf scorecard app for apple watch | Commercial | Criteria-based roundup of scoring-first apps tested hands-on: names the big apps first, says honestly what each does well, and includes indie no-GPS options | 7.7 | waiting (owner hands-on testing) | /apps/golf-caddie/guides/best-simple-golf-scorecard-apps-apple-watch/ |
| 53 | Apps that keep your club distances | golf club distance app | Commercial | Sorts the apps by how they get your numbers (you type them in, they learn them from tracked shots, or a launch monitor measures them), what each way costs, and whether the list shows on your watch. Results today are App Store listings for GPS apps, with no comparison | 7.4 | open | /apps/golf-caddie/guides/golf-club-distance-app/ |
| 55 | Golf app for beginners | golf app for beginners | Commercial | Starts from what a new golfer needs in the first ten rounds (count strokes, then putts and penalties) and which features can wait, instead of a ranked list of GPS apps | 7.1 | open | /apps/golf-caddie/guides/golf-app-for-beginners/ |
| 52 | Golf Caddie vs mScorecard | mscorecard premium | Comparison | A scorecard that adds a yearly plan and ads next to one that charges once, for golfers who score alone or in a group (mScorecard scores up to five). The results checked on 2026-12-28 were store listings and a review site; none explain what Premium adds | 6.9 | open | /apps/golf-caddie/guides/golf-caddie-vs-mscorecard/ |
| 51 | What Golfonaut costs | golfonaut cost | Comparison | Search Console shows the site for this search with no page about it (2 impressions, then 6, around position 9). Which features are free and which need Private Club, settled in the app, because Golfonaut's own pages disagree | 6.8 | waiting (owner: 5-minute check in the app) | /apps/golf-caddie/guides/golfonaut-cost/ |
| 46 | Golf Caddie vs Golf GPS++ | golf gps++ alternative | Comparison | Golf GPS++ (4,736 US ratings, checked 2026-12-21) sells the same idea, "leave your phone in the bag", with GPS and shot tracking on the watch. Which golfer needs yardages on the wrist and which only needs the score, with free vs paid checked and dated | 6.2 | open | /apps/golf-caddie/guides/golf-caddie-vs-golf-gps-plus-plus/ |
| 41 | Golf Caddie vs MyScorecard | myscorecard alternative | Comparison | MyScorecard (6,713 US ratings, checked 2026-12-21) has had no App Store update since 2024-05-01, so its users have a reason to look around. A dated free vs paid side by side for golfers who only want to score, checked on its own listing and site | 6.2 | open | /apps/golf-caddie/guides/golf-caddie-vs-myscorecard/ |
| 34 | Golf Caddie vs GolfLogix | golflogix alternative | Comparison | GolfLogix (110,000+ US ratings) appears in the App Store's "You Might Also Like" row on Golf Caddie's own listing (2026-11-30), so App Store shoppers compare the two. A dated free vs paid breakdown in the same honest format, checked on its own site | 6.0 | waiting (free tier undocumented: check in the app) | /apps/golf-caddie/guides/golf-caddie-vs-golflogix/ |
| 48 | Golf Caddie vs Garmin Golf | garmin golf app alternative | Comparison | For golfers with an iPhone or Apple Watch and no Garmin device: what Garmin Golf (7,365 US ratings, checked 2026-12-21) does without Garmin hardware, from Garmin's own pages | 5.6 | open | /apps/golf-caddie/guides/golf-caddie-vs-garmin-golf/ |
| 47 | Golf Caddie vs Lazy Guy's Golf Scorecard | lazy guy's golf scorecard alternative | Comparison | AI answers named Lazy Guy's for our own prompts (October check), and its listing also says no account and no signal needed. An honest side by side of two simple scorecards: putts, penalties, Apple Watch, Siri, and price, each checked on its listing | 5.5 | open | /apps/golf-caddie/guides/golf-caddie-vs-lazy-guys/ |
| 7 | How a golf handicap is calculated | how is golf handicap calculated | Informational | A worked World Handicap System example with real numbers (score differential, best 8 of 20, caps), sourced from the USGA Rules of Handicapping | 6.3 | open | /apps/golf-caddie/guides/how-golf-handicap-is-calculated/ |
| 20 | How to keep score in a golf scramble | how to keep score in a scramble | Informational | A worked 4-person scramble card (one team ball, one score per hole, drive-count rules) that most results describe only in text, plus how to score it as one card in any app | 6.2 | open | /apps/golf-caddie/guides/how-to-score-a-golf-scramble/ |
| 32 | Printable golf scorecard | printable golf scorecard | Informational | A clean card that prints straight from the browser, with rows for putts and penalties and no sign-up or download, where the top results are template sites (checked 2026-11-30). Also a page other sites can link to | 6.0 | open | /apps/golf-caddie/guides/printable-golf-scorecard/ |
| 23 | How to read a golf scorecard | how to read a golf scorecard | Informational | An annotated card explaining every row golfers skip (tees, yardage, stroke index, course rating and slope) and how each is used, where most results only explain the score boxes | 5.9 | open | /apps/golf-caddie/guides/how-to-read-a-golf-scorecard/ |
| 30 | Which golf stats to track as a beginner | what golf stats should i track | Informational | Three numbers (score vs par per hole, putts, penalty strokes) and what each one tells you, worked through on a real exported round, instead of the 20-stat lists aimed at single-digit players | 5.8 | open | /apps/golf-caddie/guides/golf-stats-to-track/ |
| 31 | Net double bogey explained | net double bogey | Informational | One worked card showing the per-hole maximum for handicap posting with real numbers, sourced from the USGA and R&A Rules of Handicapping; link to #7 | 5.6 | open | /apps/golf-caddie/guides/net-double-bogey/ |
| 44 | How to score best ball (four-ball) | how to score best ball golf | Informational | A worked four-player card showing which score counts on each hole, and what the other players write when they pick up (Rule 23), next to how it differs from a scramble | 5.6 | open | /apps/golf-caddie/guides/how-to-score-best-ball/ |
| 43 | Free drops: when relief costs no stroke | cart path relief rule | Informational | One table of the common no-penalty drops (cart path, sprinkler head, ground under repair, temporary water; Rule 16) with what goes on the card, completing the penalties cluster (#38, #39, #40) | 5.3 | open | /apps/golf-caddie/guides/cart-path-relief/ |
| 37 | How to keep score in match play | how to keep score in match play | Informational | A worked card for holes won, lost, and halved ("2 up", "dormie", "3 and 2") cited to Rule 3.2, plus how to keep your own stroke score at the same time | 5.1 | open | /apps/golf-caddie/guides/match-play-scoring/ |
| 49 | Golf apps by Apple Watch model (SE, Series, Ultra) | golf app for apple watch se | Commercial | The watchOS version each of 17 golf apps needs, read from its US listing the same day, matched to what each watch model can run. None of the results checked on 2026-12-28 say which apps run on an SE | 8.1 | drafted | /apps/golf-caddie/guides/golf-app-apple-watch-se/ |
| 50 | Offline golf scorecard app | offline golf scorecard app | Commercial | What each app says about playing with no signal, from its own help pages, and an Airplane Mode test any golfer can run at home. Results today are App Store listings and one company's help page. Answers AI prompt #12 | 7.8 | drafted | /apps/golf-caddie/guides/offline-golf-scorecard-app/ |
| 42 | What the GHIN app costs (retargeted from Golf Caddie vs GHIN) | ghin app cost | Comparison | GHIN's download is free and its handicap isn't, and the price depends on your state's golf association. One dated table of what six associations charge, the free trial explained, and a plain answer for golfers who only want to keep score. Results today quote vague ranges from third parties | 6.7 | drafted | /apps/golf-caddie/guides/ghin-app-cost/ |
| 45 | Golf Caddie vs Blue Tees GAME | blue tees subscription cost | Comparison | Search Console already showed the site for "blue tees subscription cost" and "blue tees game app cost" with no page about it. Blue Tees' own plan table puts scoring in the paid Core plan ($49.99 a year), so the page answers the cost question and shows how to keep the free yardages next to a free scorecard | 6.8 | published | /apps/golf-caddie/guides/golf-caddie-vs-blue-tees/ |
| 39 | How to score a ball in a penalty area (water) | water hazard penalty golf | Informational | A worked hole for each relief option under Rule 17 (stroke and distance, back-on-the-line, lateral for red) with the exact number to write, where most results list the options but not the count. Ties to the penalty counter; links to #38 | 6.5 | published | /apps/golf-caddie/guides/penalty-area-water-hazard-score/ |
| 40 | Unplayable ball: your options and how to score them | unplayable lie options golf | Informational | The three one-stroke options under Rule 19 (and two strokes in a bunker for the back-out option) as worked holes with the exact count to write; links to #38 and #39 | 6.3 | published | /apps/golf-caddie/guides/unplayable-ball-score/ |
| 36 | Do gimmes count in golf? | do gimmes count in golf | Informational | What to write on the card when you pick up a short putt, cited to the Rules of Golf (holing out in stroke play, concessions in match play) and the Rules of Handicapping (most likely score), where most results only argue etiquette | 6.3 | published | /apps/golf-caddie/guides/do-gimmes-count-in-golf/ |
| 33 | What is a good golf score? | what is a good golf score | Informational | The USGA's own WHS statistics (year-end 2025: average Handicap Index 14.0 men, 28.8 women; full distribution) turned into what a good score means at each level, with the caveat that only golfers who post scores are counted. Most results quote one unsourced "average score" | 6.3 | published | /apps/golf-caddie/guides/what-is-a-good-golf-score/ |
| 35 | Golf Caddie vs Golf GameBook | golf gamebook alternative | Comparison | Golf GameBook appears in "You Might Also Like" on Golf Caddie's App Store listing (2,300+ US ratings, checked 2026-12-07). A dated free vs paid breakdown for golfers who only want the score, same honest format as the other comparisons | 5.8 | published | /apps/golf-caddie/guides/golf-caddie-vs-golf-gamebook/ |
| 38 | How to score a lost ball or out of bounds | lost ball penalty golf | Informational | A worked card for both options, stroke and distance (Rule 18.2) and the Local Rule E-5 alternative, showing the exact number to write on each hole; most results explain the rule but not the score. Ties to the penalty counter | 6.9 | published | /apps/golf-caddie/guides/lost-ball-out-of-bounds-score/ |
| 28 | Golf Caddie vs SwingU | swingu alternative | Comparison | SwingU is a GPS and scorecard app with 136,000+ US ratings that AI answers name for scorecard prompts; its listing says "Contains: Advertising" and offers Plus, Premium, and Pro plans (checked 2026-11-30). A dated who-needs-which, checked on its own site | 6.2 | published | /apps/golf-caddie/guides/golf-caddie-vs-swingu/ |
| 10 | Stableford scoring explained | stableford scoring explained | Informational | Points table, handicap strokes by stroke index, and a worked 18-hole example converted from an ordinary stroke-play scorecard | 5.9 | published | /apps/golf-caddie/guides/stableford-scoring-explained/ |
| 26 | Golf Caddie vs Birdie (Simple Golf Scorecard) | birdie golf scorecard app | Comparison | Birdie is the scorecard app AI answers named most often for our exact prompts (October baseline), and the App Store shows it in "You Might Also Like" on Golf Caddie's listing. An honest side by side of two no-GPS, no-subscription scorecards: Birdie scores 1 to 4 players, Golf Caddie scores one golfer from the watch, Siri, and the Lock Screen | 7.0 | published | /apps/golf-caddie/guides/golf-caddie-vs-birdie/ |
| 29 | Golf scorecard app with no ads | golf scorecard app no ads | Commercial | A two-minute check any golfer can run on the App Store before downloading: the "Contains: Advertising" line in the age rating and "ad-free" listed as a paid perk, with 8 apps' listings checked that week | 6.7 | published | /apps/golf-caddie/guides/golf-scorecard-app-no-ads/ |
| 27 | Golf Caddie vs Golf Pad | golf pad alternative | Comparison | Golf Pad's free GPS is its strength (22,000+ App Store ratings); a dated free vs paid breakdown for golfers who only want the score, the same honest format as the other comparisons | 6.3 | published | /apps/golf-caddie/guides/golf-caddie-vs-golf-pad/ |
| 18 | What circles and squares mean on a golf scorecard | golf scorecard circles and squares | Informational | An annotated real scorecard (circles for birdies, squares for bogeys, double marks) that most explanations describe only in text | 6.4 | published | /apps/golf-caddie/guides/golf-scorecard-circles-and-squares/ |
| 13 | Export golf scores to a spreadsheet and analyze them with AI | export golf scores to excel | Informational | A column-by-column guide to the CSV export plus example questions to ask an AI assistant about your rounds | 7.0 | published | /apps/golf-caddie/guides/export-golf-scores-spreadsheet/ |
| 17 | Log golf as a workout on Apple Watch | apple watch golf workout | Informational | How golf rounds get into Apple Health (Workout app vs a scorecard app's Health setting), what each records, and the battery cost of each, using Apple's docs and the app's own settings | 6.8 | published | /apps/golf-caddie/guides/apple-watch-golf-workout/ |
| 24 | Keep golf score from your iPhone Lock Screen | golf scorecard lock screen | Commercial | What the Live Activity shows and what you can and can't do from the Lock Screen, straight from the app's own behaviour; no current result explains this for golf | 7.8 | published | /apps/golf-caddie/guides/golf-scorecard-lock-screen/ |
| 25 | Golf scorecard app for 9 holes | golf scorecard app 9 holes | Commercial | Front 9 vs Back 9 hole numbering, four ways to start nine holes, and copying an 18-hole round as either nine so pars carry over | 7.6 | published | /apps/golf-caddie/guides/golf-scorecard-app-9-holes/ |
| 22 | Golf Caddie vs Hole19 | hole19 alternative | Comparison | Hole19's free tier has GPS, a social network, and live leaderboards; full watch scoring is Premium. An honest who-needs-which for golfers who only want their score, with facts checked and dated | 6.1 | published | /apps/golf-caddie/guides/golf-caddie-vs-hole19/ |
| 8 | Golf Caddie vs Arccos | arccos alternative without subscription | Comparison | Arccos is a sensor-and-subscription system and Golf Caddie is a scorecard. Who needs which, with total first-year cost compared honestly | 6.1 | published | /apps/golf-caddie/guides/golf-caddie-vs-arccos/ |
| 19 | What golf apps cost in 2026 | golf app subscription cost | Comparison | One dated table of free vs paid features and US prices for TheGrint, 18Birdies, Golfshot, and Arccos, taken from each official pricing page, including which ones charge for Apple Watch scoring | 6.6 | published | /apps/golf-caddie/guides/golf-app-prices-compared/ |
| 6 | Golf Caddie vs Golfshot | golfshot alternative | Comparison | For golfers who mainly want to score on Apple Watch: what Golfshot's free tier vs Pro covers today, side by side with a one-time $2.99 option. Golfshot's watch scoring is free per its Oct 2026 blog (its App Store listing still says Pro; note it once), so the angle is battery and no-bloat scoring vs a GPS-and-tracking app | 6.8 | published | /apps/golf-caddie/guides/golf-caddie-vs-golfshot/ |
| 11 | How to find your club distances | how far should i hit each golf club | Informational | A routine to measure your own carry distances (range vs course, typical shot, not your best one) and a simple table to fill in, instead of generic distance charts | 7.2 | published | /apps/golf-caddie/guides/how-to-find-your-club-distances/ |
| 21 | Keep score on Apple Watch without your iPhone | keep score on apple watch without phone | Commercial | What actually works on the watch when the iPhone is left in the bag or out of range, what syncs later, and what still needs the phone, from the app's docs, instead of the generic "leave your phone in the cart" tips | 7.5 | merged | /apps/golf-caddie/guides/apple-watch-golf-without-iphone/ (merged into the without-GPS guide on 2026-11-14; old URL redirects) |
| 16 | Golf Caddie vs TheGrint | thegrint alternative | Comparison | TheGrint is built around handicaps, social rounds, and GPS; an honest who-needs-which for golfers who mainly want to score, with TheGrint's strengths acknowledged and its pricing checked and dated | 6.1 | published | /apps/golf-caddie/guides/golf-caddie-vs-thegrint/ |
| 9 | Golf Caddie vs 18Birdies | 18birdies alternative | Comparison | 18Birdies' free tier is generous (GPS, scorecard, handicap). Golf Caddie is the pick only if you want no account, no GPS, and wrist or Siri scoring | 6.1 | published | /apps/golf-caddie/guides/golf-caddie-vs-18birdies/ |
| 15 | Golf scorecard app without a subscription | golf app no subscription | Commercial | One-time purchase vs subscription for golf apps, exactly what's free and what Pro costs in Golf Caddie (from the data file), and how to check any app's in-app purchases on the App Store before downloading. No competitor prices unless verified and dated | 8.3 | published | /apps/golf-caddie/guides/golf-scorecard-app-without-subscription/ |
| 12 | Keep score in golf with Siri | can siri keep score in golf | Commercial | The exact Siri phrases that work on iPhone and Apple Watch (from the app's source), what Siri says back, and when voice beats tapping | 7.1 | published | /apps/golf-caddie/guides/keep-score-in-golf-with-siri/ |
| 14 | Apple Watch battery for 18 holes of golf | apple watch battery golf round | Commercial | Which settings actually drain the Watch during a round (GPS apps, workout sessions, Health modes, Low Power Mode), with no invented percentages | 6.5 | published | /apps/golf-caddie/guides/apple-watch-battery-golf-round/ |
| 1 | Apple Watch golf scorecard without GPS | apple watch golf scorecard without gps | Commercial | Why some golfers skip GPS (battery, signal, speed) and what scoring from the wrist looks like, with honest trade-offs vs GPS apps | 8.1 | published | /apps/golf-caddie/guides/apple-watch-golf-scorecard-without-gps/ |
| 2 | How to keep score in golf | how to keep score in golf | Informational | A scorecard walkthrough of one real hole (strokes, putts, penalties, score vs par) that beginners can follow on paper or in an app | 7.8 | published | /apps/golf-caddie/guides/how-to-keep-score-in-golf/ |
| 4 | Golf scorecard app with no account | golf scorecard app no account | Commercial | What sign-up-free means in practice (where rounds are stored, backup, export, privacy) and how to check any app before downloading | 7.5 | published | /apps/golf-caddie/guides/golf-scorecard-app-no-account/ |
| 5 | How to track putts | how to track putts in golf | Informational | What counts as a putt (fringe, chips with putter), putts per round and per GIR benchmarks from cited sources, and a simple per-hole tracking routine | 7.1 | published | /apps/golf-caddie/guides/how-to-track-putts/ |

**Next up (ranked by download intent):** next run: #54 digital golf scorecard, #53 club distance app, and #52 mScorecard (one comparison), with #55 golf app for beginners as the reserve. Before writing #54, look at the live results page: if Google shows mostly app listings, answer it in a section on the home page instead, because that page's job is the closest. After that: #46 Golf GPS++, #41 MyScorecard, #48 Garmin Golf, #47 Lazy Guy's (verify each on its own site first). Waiting on the owner: #3 (hands-on testing), #51 Golfonaut and #34 GolfLogix (a short check in each app of what stays free). Then the general golf topics by score: #7, #20, #32, #23, #30, #31, #44, #43, #37. Per Fable's guide, the App Store listing and one backlink a week still come before new pages.

**Checked and dropped, 2026-12-28:** "golf score calculator" (steady autocomplete demand, but several free hole-by-hole calculators already rank, so we'd add nothing). No autocomplete demand for: a golf app for seniors or kids, scoring with the Action Button, sharing a scorecard, a one-player scorecard, or Family Sharing.

**Prices guide (#19) and the premium query:** Search Console shows it ranks for "what features justify paying for a premium golf scoring app?" (63 impressions, position 4.4, 0 clicks, StoRank brief 2026-11-30) and at position 1 for "which golf apps let me try advanced features before subscribing?". StoRank's `seo-weekly` changed its title, meta description, and answer box on 2026-11-30 (logged as pending). Don't change it again before the 2027-01-04 run judges it (Google's December core update ran Dec 2 to 18, so 2026-12-28 is too early). After that, add Blue Tees GAME (#45) and the GHIN cost guide (#42) to its "side-by-side with a single app" links. Checked 2026-11-24 and dropped: "Caddie HQ" (no App Store app by that name found) and "Scoring Zone" (a short-game practice app with 9 ratings, not a scorecard competitor). "Caddie HQ alternatives" still shows in Search Console (22 impressions, position 7.2), but no matching golfer-facing app was found, so it stays dropped.

## Topic details

Target query first, then related queries the page should also answer (AI search runs several related queries per question, so cover them on one page).

### 1. Apple Watch golf scorecard without GPS
- **Related queries:** golf app that doesn't drain apple watch battery; keep score on apple watch without phone; golf scorecard no signal.
- **Information gain:** a first-hand, honest "who should skip GPS" decision guide. Current results are App Store listings and generic "best GPS app" roundups.
- **Score:** impact 8, fit 10, search 5, resources 9.
- **Evidence (owner-confirmed 2026-11-08):** on the owner's Apple Watch SE, Golf Caddie lasts all 18 holes; the reason for building it was that the big apps never lasted a round on that watch. State it as first-hand experience, no percentages. Follow-up: add it to this live guide (body copy change, show before → after).
- **AI visibility prompts:** #2, #5, #11, #12.

### 2. How to keep score in golf
- **Related queries:** how to fill out a golf scorecard; what counts as a stroke; golf score terms (birdie, bogey); how to count penalty strokes.
- **Information gain:** a worked hole with an annotated scorecard image. Most top results are text-only definitions.
- **Score:** impact 7, fit 8, search 9, resources 8.
- **Evidence:** Rules of Golf (USGA/R&A) for strokes and penalty strokes. Link the primary rules pages.

### 3. Best simple golf scorecard apps for Apple Watch (2026)
- **Related queries:** best free golf app for apple watch; golf app with one-time purchase; apple watch golf app no subscription.
- **Information gain:** scoring-first criteria (taps per hole, works without phone or signal, account required, price model) applied to each app after actually using it. Current results are mostly GPS-focused or low-quality.
- **Score:** impact 8, fit 8, search 8, resources 5 (needs hands-on testing of 5–7 apps).
- **Candidates (verify each on its own listing before writing):** Golfshot, TheGrint, 18Birdies (big apps); SwipeScore, Memo Score, GolfRSS (indie, scoring-first); Golf Caddie.
- **Risk (ai-seo skill):** a self-ranked list can earn citations that end up recommending the competitors. Follow the honest pattern: lead with the strongest-known apps and what they do well, then where a simpler app wins. Refresh the year in the title every January.

### 4. Golf scorecard app with no account
- **Related queries:** golf app without sign up; private golf score app; golf app that doesn't sell data.
- **Information gain:** a practical checklist (App Store privacy label, sign-in wall, where data lives, export) any golfer can apply to any app.
- **Score:** impact 7, fit 10, search 4, resources 9.
- **Evidence:** Golf Caddie's privacy policy and App Store privacy label; Apple's privacy label docs.

### 5. How to track putts
- **Related queries:** average putts per round by handicap; does a putt from the fringe count; putts per green in regulation.
- **Information gain:** a clear rule for edge cases plus a 3-number routine (putts, first-putt distance, 3-putts). Keep benchmarks only where a source can be cited.
- **Score:** impact 6, fit 9, search 6, resources 8.

### 6. Golf Caddie vs Golfshot
- **Related queries:** golfshot pro worth it; golfshot apple watch free; golfshot without subscription.
- **Information gain:** a feature-by-feature table of what's free vs paid on the Watch today (dated), for golfers who mainly want scoring.
- **Score:** impact 7, fit 8, search 5, resources 6.
- **Checked 2026-11-02 (official sources):** Pro $79.99/yr, Champions $99.99/yr, also $14.99/mo and $5.99/wk; 7-day trial ([get-pro](https://golfshot.com/get-pro), [facts](https://golfshot.com/facts-about-golfshot)). 47,000+ courses (App Store, facts page).
- **Re-checked 2026-11-08:** the current US App Store listing is id622851626 (the old id360506561 link 404s). It lists "Apple Watch scoring" under what Pro unlocks; the facts page lists scoring and "Apple Watch support" under Free. Prices unchanged.
- **Drafted 2026-11-08** as /apps/golf-caddie/guides/golf-caddie-vs-golfshot/. App Store listing (id622851626, checked 2026-11-08): free tier "Contains: Advertising"; Pro unlocks "ad-free experience"; privacy label lists Location, Contact Info, Identifiers, Usage Data under Data Used to Track You; IAPs include Pro $79.99, $14.99, $5.99 and Champions $99.99. Account requirement not stated, so not claimed.
- **Resolved 2026-11-08 (owner supplied the blog):** Golfshot's Oct 8, 2026 blog post (https://golfshot.com/blog/do-you-need-a-golf-watch-or-just-a-golf-app) says "On Apple Watch it gives you GPS yardages and scoring for free"; Pro ($79.99/yr) adds Auto Shot Tracking and Auto Putt Tracking (Series 8+), Strokes Gained, Green Maps. Treat watch scoring as free; mention the App Store listing's "Pro" wording once. The prices guide was corrected to match. Earlier note, kept for history:
- **Conflict (superseded):** Apple Watch scoring is listed under Pro on the US App Store listing and in the get-pro page's Pro column, but Golfshot's Oct 8, 2026 blog post says watch "GPS yardages and scoring" are free. GHIN posting is free on the facts page but under Pro on get-pro. Owner: check in the Golfshot app which tier watch scoring needs, then write.

### 7. How a golf handicap is calculated
- **Related queries:** what is a score differential; how many rounds for a handicap; best 8 of 20 explained; net double bogey.
- **Information gain:** one fully worked example (from scores to Handicap Index) with every number shown.
- **Score:** impact 6, fit 5 (Golf Caddie doesn't calculate handicaps; say so plainly), search 9, resources 6.
- **Evidence:** USGA Rules of Handicapping and the WHS FAQ (best 8 of the most recent 20 differentials; a Handicap Index needs 54 holes; exceptional score, soft cap, and hard cap). Check for any rule revision after 2024 before writing.
- **Careful:** an official Handicap Index requires posting through an authorized golf association. Don't imply the app replaces that.

### 8. Golf Caddie vs Arccos
- **Related queries:** arccos worth it; arccos subscription cost; arccos without membership.
- **Information gain:** a total first-year cost comparison and "who each is for." Arccos's strokes-gained analysis is a real strength to acknowledge.
- **Score:** impact 6, fit 7, search 5, resources 6.
- **Checked 2026-11-08 (arccosgolf.com and the US App Store listing id841396631):** Game Tracking Membership $199.99/yr, "1st Year included" with Air ($349.99), Smart Sensors ($249.99), or Smart Laser ($299.99). Strokes Gained by four facets, AI "plays like" GPS rangefinder, Smart Club Distances, works with Apple Watch. **Not verified:** monthly price, an app-only plan, what works after the included year without renewing, the watch's tier, account requirement, privacy label. The page doesn't claim any of these. Drafted as /apps/golf-caddie/guides/golf-caddie-vs-arccos/; re-check prices each January.

### 9. Golf Caddie vs 18Birdies
- **Related queries:** 18birdies premium worth it; 18birdies free features; 18birdies apple watch.
- **Information gain:** an honest "you may not need to switch" framing. 18Birdies' official help center lists a free tier with GPS, digital scorecard, handicap tracking, and stats.
- **Score:** impact 6, fit 7, search 5, resources 6.
- **Checked 2026-11-02:** Premium $99.99/yr or $19.99/mo (7-day trial), $7.99/wk (no trial) on [18birdies.com/premium](https://18birdies.com/premium/). Free tier includes Apple Watch scoring (App Store free list). Account requirement not stated on the pages checked, so the page doesn't claim it. Drafted as /apps/golf-caddie/guides/golf-caddie-vs-18birdies/; re-check prices each January.

### 10. Stableford scoring explained
- **Drafted 2026-12-07** as /apps/golf-caddie/guides/stableford-scoring-explained/. Points table checked against the R&A's Rule 21.1b table image; stroke index from the R&A Rules of Handicapping Appendix E. Worked example round labeled as an example; includes an export formula (`=MAX(0, 2 - M2)`).
- **Related queries:** stableford points table; modified stableford; how many points is good in stableford.
- **Information gain:** a worked conversion from a stroke-play card to Stableford points, including handicap strokes by stroke index.
- **Score:** impact 5, fit 5 (Golf Caddie records strokes; it doesn't score Stableford. Explain how to convert by hand), search 8, resources 8.
- **Evidence:** standard points (0 for double bogey or worse, 1 bogey, 2 par, 3 birdie, 4 eagle, 5 albatross); about 36 points means playing to handicap. Cite the Rules of Golf (Stableford is in Rule 21.1).

### 11. How to find your club distances
- **Related queries:** golf club distance chart; how far should i hit my 7 iron; average club distances.
- **Information gain:** top results are generic charts of "average" distances. Ours teaches golfers to measure their own typical carry (on the range and on the course) and record it. Only include average-distance numbers if a primary source can be cited.
- **Score:** impact 7, fit 7, search 8, resources 7.
- **Product tie-in:** Club distances on iPhone (free) and Apple Watch (Pro); 14 standard clubs pre-seeded.
- **Drafted 2026-11-08** as /apps/golf-caddie/guides/how-to-find-your-club-distances/. No average-distance numbers. Rules facts from R&A Rule 4.3a (yardages gathered before the round allowed; DMDs allowed unless Model Local Rule G-5; measuring elevation not allowed).

### 12. Keep score in golf with Siri
- **Related queries:** siri golf score; hands-free golf scorecard; apple watch siri golf.
- **Information gain:** no current page lists Siri phrases that actually work for golf scoring. Quote them exactly from `Logic/GolfIntents.swift` (8 shortcuts).
- **Score:** impact 6, fit 10, search 4, resources 9.
- **AI visibility prompt:** #6.

### 13. Export golf scores to a spreadsheet and analyze them with AI
- **Related queries:** golf stats spreadsheet; analyze golf rounds chatgpt; golf scorecard to excel.
- **Information gain:** a column-by-column explanation of a real export and specific questions to ask an AI ("Which holes cost me the most strokes vs par?"). No made-up results.
- **Score:** impact 6, fit 9, search 5, resources 9.
- **AI visibility prompt:** #15. Feature live since v1.5.3.

- **Drafted 2026-11-24** as /apps/golf-caddie/guides/export-golf-scores-spreadsheet/. Column list and file details from the app's REQUIREMENTS (Your Data section); formulas use columns A to M of that layout. TODO(owner) in the page: screenshots of the Export button and of a real export opened in a spreadsheet.
### 14. Apple Watch battery for 18 holes of golf
- **Related queries:** golf app drains apple watch battery; apple watch low power mode golf.
- **Information gain:** a settings-by-settings explanation using the app's own wording (Save Summary "no battery impact"; Full Session "the most impact on battery life") plus Apple's documented Low Power Mode behavior. Cite Apple Support for any Watch battery claims; no invented percentages.
- **Score:** impact 6, fit 8, search 5, resources 7.
- **Refreshed 2026-11-08:** answer and first section now include the owner's Apple Watch SE experience (lasts all 18 holes with Golf Caddie), labeled as one golfer's watch, not a lab test.

### 15. Golf scorecard app without a subscription
- **Related queries:** golf app one time purchase; golf gps app without subscription; free golf scorecard app no ads.
- **Information gain:** a plain explanation of how App Store one-time purchases differ from subscriptions (what you keep, what renews), Golf Caddie's exact free vs Pro split rendered from `_data/golf_caddie.yml`, and a checklist for spotting subscriptions on any app's App Store page before downloading.
- **Score:** impact 8, fit 10, search 6, resources 9.
- **Careful:** competitor pricing only if checked on their official site that week, with "as of <Month YYYY>". The price is the US price; include `price_note`.
- **AI visibility prompt:** #10.

### 16. Golf Caddie vs TheGrint
- **Related queries:** thegrint free vs pro; thegrint apple watch; golf app like thegrint without account.
- **Information gain:** a fair who-needs-which comparison. TheGrint's handicap and social features are real strengths; Golf Caddie fits golfers who only want to score, privately.
- **Score:** impact 6, fit 7, search 5, resources 6.
- **Checked 2026-11-02:** Pro $59.99/yr, 7-day trial; "On the watch, any score tracking requires Pro" ([apple-watch page](https://thegrint.com/features/apple-watch)); US handicap via a linked or purchased Handicap ID ([free vs pro](https://thegrint.com/features/free-vs-pro)). Account requirement not stated, so the page doesn't claim it. Drafted as /apps/golf-caddie/guides/golf-caddie-vs-thegrint/; re-check prices each January.

### 17. Log golf as a workout on Apple Watch
- **Related queries:** does apple watch track golf; golf workout apple health; apple watch golf calories.
- **Information gain:** the two ways a round reaches Apple Health (Apple's Workout app vs a scorecard app's Health setting), what each records, and the battery trade-off, from Apple's docs and Golf Caddie's Save Summary / Full Session wording.
- **Score:** impact 6, fit 8, search 6, resources 8.

- **Drafted 2026-11-24** as /apps/golf-caddie/guides/apple-watch-golf-workout/. Apple confirms Golf is a Workout app type (support.apple.com/105089). Golf Caddie settings from the app's help text and REQUIREMENTS §5. No battery claims; links to the battery guide. Full Session's saved metadata isn't documented, so the page doesn't claim it. TODO(owner): screenshots of the setting and of a saved workout in Health.
### 18. What circles and squares mean on a golf scorecard
- **Related queries:** golf scorecard symbols; double circle golf; how to mark a bogey on a scorecard.
- **Information gain:** a real annotated scorecard image showing each mark, from the share card Golf Caddie generates. Check the app's share-card code for exactly which marks it draws before writing.
- **Score:** impact 5, fit 7, search 7, resources 9.

- **Drafted 2026-11-24** as /apps/golf-caddie/guides/golf-scorecard-circles-and-squares/. Marks verified in the app's share card code (ScoreShareCard.swift): double circle at 2+ under par, circle for birdie, plain for par, square for bogey, double square at 2+ over. TODO(owner): a sharper share card showing all four marks.
### 19. What golf apps cost in 2026
- **Related queries:** golf app prices compared; which golf apps are free on apple watch; cheapest golf gps app subscription.
- **Information gain:** current results quote stale prices (this week's research found $69–$89/yr figures on older pages for apps now at $79.99–$99.99). One table with each price and the free-vs-paid line for watch scoring, linked to each official pricing page and dated.
- **Score:** impact 7, fit 7, search 6, resources 6.
- **Checked 2026-11-08:** TheGrint Pro $59.99/yr, 7-day trial, watch scoring Pro. Golfshot Pro $79.99/yr, Champions $99.99/yr, $14.99/mo, $5.99/wk (tier not named), 7-day Pro trial. 18Birdies Premium $99.99/yr, $19.99/mo (7-day trial), $7.99/wk (no trial); watch scoring in the free list of the US App Store listing (id892700751). Arccos as under #8. Drafted as /apps/golf-caddie/guides/golf-app-prices-compared/ with 3-season totals and a monthly-vs-yearly table; re-check prices each January.

### 20. How to keep score in a golf scramble
- **Related queries:** scramble golf rules; how many drives do you need in a scramble; scramble scoring with handicaps.
- **Information gain:** a worked team card for 4 players with drive-usage tracking. Golf Caddie scores one ball per round, so a scramble's team ball fits it naturally (say so plainly; no team features implied).
- **Score:** impact 5, fit 7, search 7, resources 8.
- **Careful:** a scramble is a format, not a form of play in the Rules of Golf; say minimum-drive rules are set by each event.

### 21. Keep score on Apple Watch without your iPhone
- **Related queries:** apple watch golf app without phone; leave phone in golf bag apple watch; does apple watch golf app need iphone nearby.
- **Information gain:** a plain answer to what works on the watch alone (scoring, club distances), what syncs back to the iPhone later, and what needs the phone, based on the app's docs. Current results are generic Apple Watch tips or GPS app listings.
- **Score:** impact 7, fit 9, search 6, resources 8.
- **Verified 2026-11-08:** owner confirmed scoring on the watch with the iPhone left in the bag, then syncing. REQUIREMENTS §4.1: when the watch is out of range, changes are queued (`transferUserInfo`) and delivered on reconnect; §3.3: Quick Start creates the round on the watch. Trial starts on the iPhone; club distances, pars, and settings are set on the iPhone. Watch app is Pro. Drafted as /apps/golf-caddie/guides/apple-watch-golf-without-iphone/.
- **AI visibility prompt:** #5.

### 22. Golf Caddie vs Hole19
- **Related queries:** hole19 premium worth it; hole19 apple watch free; hole19 subscription cost.
- **Information gain:** Hole19 was named by AI engines for prompts #2 and #11 in the October baseline; a dated free vs Premium breakdown with its strengths acknowledged.
- **Score:** impact 6, fit 7, search 5, resources 6.
- **Checked 2026-11-16 (hole19golf.com, its Premium and Apple devices pages, US App Store listing id794462227, v7.0.1):** free: GPS distances on 42,000+ courses, digital scorecard, course preview, Apple Watch GPS, LivePlay leaderboards, social network. Premium: shot tracker, handicap calculator, stats, club recommendation, "Watch Scoring: Full input on your wrist", maps on watch, ad-free. "Simple Scoring" on the watch is marked free. Intelligence tier: Otto AI caddie, auto shot detection, Strokes Gained. Site prices are in euros (Premium €69.99/yr, €14.99/mo; Intelligence €99.99/yr); **US prices not verified**, so the page quotes euros and says so. 14-day trial. Requires iOS 18.0+. Account requirement and privacy label not verified, so not claimed.
- **Drafted 2026-11-16** as /apps/golf-caddie/guides/golf-caddie-vs-hole19/. Re-check prices each January, and add the US price if the owner confirms it in the App Store.

### 23. How to read a golf scorecard
- **Related queries:** what is stroke index on a golf scorecard; what do course rating and slope mean; golf scorecard abbreviations.
- **Information gain:** one annotated card covering every row (tees, yardages, par, stroke index/handicap row, rating and slope), where most results only explain the score boxes.
- **Score:** impact 5, fit 6, search 7, resources 7.
- **Evidence:** WHS / USGA Rules of Handicapping for rating, slope, and stroke index. Links to #2 (keep score) and #18 (circles and squares); keep the penalty table on #2 and don't repeat it.

### 24. Keep golf score from your iPhone Lock Screen
- **Related queries:** golf live activity app; keep golf score without unlocking iphone; golf scorecard dynamic island.
- **Information gain:** exactly what the Live Activity shows, which tasks work from the Lock Screen and which need the app, and how it syncs with Apple Watch. From the app's help text and REQUIREMENTS 2.6.
- **Score:** impact 8, fit 10, search 4, resources 9.
- **Drafted 2026-11-16** as /apps/golf-caddie/guides/golf-scorecard-lock-screen/. TODO(owner) in the page: a real Lock Screen photo, a Dynamic Island screenshot, and the App Store review that praises this feature (with permission).

### 25. Golf scorecard app for 9 holes
- **Related queries:** how to keep score for 9 holes; front 9 back 9 scorecard app; do 9 hole scores count for handicap.
- **Information gain:** why to pick the nine you're actually playing (hole numbers), four ways to start nine holes, and copying an 18-hole round as the Front 9 or Back 9 with pars carried over.
- **Score:** impact 7, fit 10, search 5, resources 9.
- **Drafted 2026-11-16** as /apps/golf-caddie/guides/golf-scorecard-app-9-holes/. Handicap line from R&A Rule 2.1 only; the 2024 nine-hole conversion method could not be verified (USGA pages blocked), so the page doesn't describe it. TODO(owner): screenshot of the Copy options.

### 26. Golf Caddie vs Birdie (Simple Golf Scorecard)
- **Related queries:** birdie simple golf scorecard; simple golf scorecard app no gps; golf scorecard app for 4 players no subscription.
- **Information gain:** the October AI-visibility baseline named "Birdie — Simple Golf Scorecard" more than any other app for prompts #1, #2, #4, #11, and #12. No page compares the two simple, no-GPS, no-subscription scorecards honestly.
- **Score:** impact 8, fit 8, search 4, resources 7.
- **Checked 2026-11-24 (US App Store search, id6759264088, v2.9.9, 5 ratings):** describes itself as "No GPS draining your battery. No subscriptions. No account required" and tracks 1 to 4 players. Verify pricing, in-app purchases, Apple Watch support, and privacy label on its listing and site the week it's written. Say plainly that Birdie scores a group and Golf Caddie scores one golfer.
- **Checked 2026-11-30 (US App Store listing and birdiegolf.pages.dev):** seller Pragmatiq; free download with two complete rounds, then Birdie Pro $4.99 one-time IAP for unlimited rounds and full stats. Its website still says $3.99 one-time with no in-app purchases (stale; the page quotes the App Store and notes the website once). Apple Watch app "Included" (website). 1 to 4 players, par per hole, round history, trends, score distribution, share, iCloud sync, optional net scoring from an entered playing handicap, course and slope rating (v2.9.9 notes). Privacy label: Data Not Linked to You (Usage Data, Diagnostics); anonymous TelemetryDeck analytics; says no ads; age rating 4+ with no "Contains" line. Requires iOS 17.0. Putts, penalties, Siri, and Live Activity aren't mentioned on its listing or site, so the page says "not listed" and claims nothing more. Shown in "You Might Also Like" on Golf Caddie's own App Store listing.
- **Drafted 2026-11-30** as /apps/golf-caddie/guides/golf-caddie-vs-birdie/. TODO(owner): play one round with each app and add one first-hand line.

### 27. Golf Caddie vs Golf Pad
- **Related queries:** golf pad premium worth it; golf pad apple watch; golf pad vs 18birdies.
- **Information gain:** a dated free vs paid breakdown in the same honest format as the other comparisons.
- **Score:** impact 6, fit 6, search 5, resources 6.
- **Checked 2026-11-24:** Golf Pad GPS Range Finder (id446320556, 22,000+ ratings) leads with free GPS distances and Apple Watch support. Nothing else verified yet.
- **Checked 2026-11-30 (golfpadgps.com home page and FAQ; US App Store listing v22.7.10, seller Contorra LLC):** free with no time limit: GPS front/middle/back on 43,000+ courses, aerial maps, shot and club tracking, live leaderboards, tournament mode, scoring for up to 4 golfers with putts, penalties, fairways, and sand saves. Premium $29.99–$49.99/yr (website FAQ); the App Store lists several Premium subscription prices, mostly $39.99; annual, auto-renews unless cancelled 24 hours before the period ends; 14-day trial. Premium adds Plays Like, club recommendations, green contour maps, Strokes Gained, advanced stats, USGA Handicap Index posting, watch maps, more games, ad-free. Age rating: "Contains: Advertising". No "Data Used to Track You" section. Requires iOS 16.0. **Conflict:** the website FAQ says the watch app includes scoring and only maps need Premium; the App Store listing puts "keep score" under Premium's advanced Apple Watch features. The page reports both and tells readers to check in the app. Account requirement not verified, so not claimed.
- **Drafted 2026-11-30** as /apps/golf-caddie/guides/golf-caddie-vs-golf-pad/. Re-check prices each January.

### 28. Golf Caddie vs SwingU
- **Drafted 2026-12-07** as /apps/golf-caddie/guides/golf-caddie-vs-swingu/. Checked 2026-12-07 on swingu.com: Basic free; Plus $59.99 billed annually ($4.99/mo); Pro $99.99 billed annually ($8.33/mo). Free: GPS, scorecard (score and putts), handicap estimate, shot tracking, Golf Genius events, Apple Watch distances and scoring for a group. Penalties are in Plus's enhanced scorecard (listing). No trial confirmed; account requirement not stated (registered users get a partner-promotions newsletter), so neither is claimed.
- **Related queries:** swingu pro worth it; swingu apple watch; swingu free features.
- **Score:** impact 6, fit 6, search 5, resources 6.
- **Checked 2026-11-24:** SwingU Golf GPS by Golf Genius (id332116103, 130,000+ ratings), a GPS and scorecard app. Nothing else verified yet.
- **Checked 2026-11-30 (US App Store listing v8.8.9, seller Swing By Swing Golf, LLC; 136,000+ ratings):** age rating "Contains: Advertising"; IAPs named SwingU Plus ($59.99), Premium ($14.99, $13.99 monthly, $99.99 yearly), and Pro ($99.99, $14.99); Data Used to Track You: Location, Identifiers; Third-Party Advertising listed as a purpose; requires iOS 15.0. Still to verify on swingu.com: what each tier includes, watch scoring tier, trial.

### 29. Golf scorecard app with no ads
- **Related queries:** golf app without ads; ad free golf scorecard; does golfshot have ads.
- **Information gain:** the App Store check most guides skip: the age rating line "Contains: Advertising" and "ad-free" sold as a paid perk, with examples from listings checked that week (Golfshot's listing showed both on 2026-11-08; Hole19 lists an ad-free experience under Premium).
- **Score:** impact 7, fit 8, search 4, resources 8.
- **Careful:** keep it distinct from the no-account and no-subscription guides (query and angle are about ads only).
- **Checked 2026-11-30 (US App Store listings):** age rating "Contains: Advertising" on Golfshot, Golf Pad, Hole19, SwingU, and TheGrint; not on 18Birdies (it lists Messaging and Chat, User-Generated Content, Social Media), Birdie, or Golf Caddie. "Ad-free" sold as a paid perk: Golfshot Pro, Hole19 Premium, Golf Pad Premium. Third-Party Advertising purpose: Golfshot, Hole19, SwingU. Apple's definition of the Advertising capability ("Paid promotion of products or services within the app") is on its age ratings values and definitions page; a 4+ app may contain advertising.
- **Drafted 2026-11-30** as /apps/golf-caddie/guides/golf-scorecard-app-no-ads/. TODO(owner): screenshot of Golf Caddie's own listing (age rating and privacy card). Re-check the table every few months; listings change with each update.

### 30. Which golf stats to track as a beginner
- **Related queries:** golf stats for beginners; what stats should a golfer track; most important golf stats.
- **Information gain:** a short list of three numbers a beginner can record every round, worked through on a real exported round from the owner.
- **Score:** impact 5, fit 7, search 6, resources 6. Needs the owner's real export (no invented rounds).

### 31. Net double bogey explained
- **Related queries:** max score per hole handicap; net double bogey calculator; what is net double bogey.
- **Information gain:** one worked card with real numbers, sourced from the Rules of Handicapping.
- **Score:** impact 4, fit 5, search 7, resources 6. The USGA site blocked automated fetches on 2026-11-16; use the R&A's Rules of Handicapping pages as the primary source.

### 32. Printable golf scorecard
- **Related queries:** blank golf scorecard pdf; golf scorecard template with putts; printable 9 hole golf scorecard.
- **Information gain:** the top results (checked 2026-11-30) are template sites. Ours is a clean card that prints from the browser with print CSS, with rows for putts and penalties to match how the keep-score guide (#2) teaches it, and no sign-up or download. It's also a useful thing for other golf sites to link to, which helps with links.
- **Score:** impact 5, fit 6, search 8, resources 6 (needs a print stylesheet and a check on paper).
- **Careful:** one page with a front 9 and back 9 card, not one page per course. Link to #2 for how to fill it in.

### 33. What is a good golf score?
- **Drafted 2026-12-07** as /apps/golf-caddie/guides/what-is-a-good-golf-score/. usga.org blocks automated reads, so the owner saved the USGA's U.S. Handicapping Statistics page (whs-stats.html) as a PDF: 3.68M golfers with a Handicap Index (3.03M men, 0.65M women), average 14.0 men and 28.8 women as of year-end 2025, full distribution by range. Best 8 of 20 from R&A Rule 5.2; Course Handicap from R&A Rule 6 (formula not quoted: it's an image on randa.org). Re-check the USGA page each January for the new year-end figures.
- **Related queries:** average golf score for 18 holes; good score for a beginner golfer; average golf handicap.
- **Information gain:** primary data from the USGA's 2024 Golf Scorecard (average Handicap Index 14.2 for men and 28.7 for women, per search results on 2026-11-30; open the USGA page and check for a 2025 edition before writing), turned into score-vs-par targets by level. Say plainly that golfers with a handicap are a subset who score better than golfers overall. Most results quote one unsourced average.
- **Score:** impact 5, fit 6, search 9, resources 7.
- **Careful:** the National Golf Foundation's "about 94" average appears in secondary sources; cite it only if the NGF's own page confirms it. Link to #7 (handicap) and #2.

### 34. Golf Caddie vs GolfLogix
- **Checked 2026-12-07 (listing v9.1.8 and golflogix.com):** Premium $69.99/yr, $13.99/mo, $6.99/wk on the site; listing IAPs also name Plus and Champion memberships. "Try all Premium features free on your first 9 holes." The site lists scoring, stats, handicap, and Apple Watch under Premium; what stays free afterwards isn't documented, so the page waits. Age rating 13+, "Contains: Advertising", Social Media, Location Sharing; requires iOS 18.0.
- **Related queries:** golflogix premium cost; golflogix apple watch; golflogix free vs paid.
- **Information gain:** a dated free vs paid breakdown for golfers who only want the score. GolfLogix (id322399059, 110,000+ US ratings) appears in "You Might Also Like" on Golf Caddie's own App Store listing (2026-11-30).
- **Score:** impact 6, fit 6, search 6, resources 6. Nothing about its plans verified yet; check its site and listing the week it's written.

### 35. Golf Caddie vs Golf GameBook
- **Related queries:** golf gamebook premium; golf gamebook apple watch; golf gamebook free vs paid.
- **Information gain:** a dated free vs paid breakdown for golfers who only want the score. Golf GameBook (id409307935, 2,330 US ratings, checked 2026-12-07) is in "You Might Also Like" on Golf Caddie's listing.
- **Score:** impact 6, fit 6, search 5, resources 6. Verify plans, ads, and watch scoring on its site and listing the week it's written.

### 36. Do gimmes count in golf?
- **Related queries:** what is a gimme in golf; can you take gimmes in stroke play; gimme for handicap.
- **Information gain:** what to write on the card when you pick up, with citations: stroke play requires holing out (Rule 3.3c), match play allows concessions (Rule 3.2b), and the Rules of Handicapping's "most likely score" for holes not finished. Most results only argue etiquette.
- **Score:** impact 5, fit 7, search 7, resources 8.

### 37. How to keep score in match play
- **Related queries:** what does dormie mean; what does 3 and 2 mean in golf; match play scoring explained.
- **Information gain:** a worked card of holes won, lost, and halved with the running status ("2 up", "dormie", "3 and 2"), cited to Rule 3.2, and how to keep your own stroke score alongside.
- **Score:** impact 4, fit 4 (Golf Caddie scores one golfer's strokes, not a match), search 8, resources 7.

### 38. How to score a lost ball or out of bounds
- **Related queries:** stroke and distance penalty; local rule E-5 explained; how many strokes for out of bounds.
- **Information gain:** a worked hole for each option (re-tee under stroke and distance, Rule 18.2; drop under Local Rule E-5 when the Committee adopts it) with the exact score to write, plus counting it in an app's penalty counter. Keep the general penalty table on #2 and link to it.
- **Score:** impact 6, fit 7, search 8, resources 8. Source: the R&A's Rules of Golf pages (randa.org reads fine; checked 2026-12-07).

### 39. How to score a ball in a penalty area (water)
- **Related queries:** red vs yellow stakes golf; water hazard drop rules; penalty area relief options.
- **Information gain:** worked holes for each Rule 17 option with the exact strokes to write; the general penalty table stays on #2.
- **Score:** impact 5, fit 7, search 8, resources 8. Source: R&A Rule 17 (randa.org reads fine).

### 40. Unplayable ball: your options and how to score them
- **Related queries:** unplayable lie rule; can you declare a ball unplayable in a bunker; unplayable ball penalty.
- **Information gain:** the Rule 19 options as worked holes with the count to write, including the two-stroke bunker option.
- **Score:** impact 5, fit 7, search 7, resources 8. Source: R&A Rule 19.

### 35 and 38, drafted 2026-12-14
- **#35 Golf GameBook** (golfgamebook.com Gold page and FAQ, US listing v13.12.1, checked 2026-12-14): free version scores individual stroke play with or without handicap, live leaderboards, feed, challenges; Gold (€59.99/yr with 14-day trial, €19.99/mo; US listing Gold Membership $59.99) adds 20 game formats, adding players, GPS, statistics (shots, putts, penalties), tournaments, Reds vs Blues, no ads. Listing: 13+, "Contains: Advertising", tracks contact info, identifiers, usage data; requires iOS 15.0. Apple Watch tier not stated, so not claimed.
- **#38 Lost ball / out of bounds:** R&A Rule 18.2a (3-minute search), 18.2b (stroke and distance), 18.3 (provisional, announcing), Model Local Rule E-5 (two strokes, Committee must adopt, not for penalty areas or unplayable balls).

### 41. Golf Caddie vs MyScorecard
- **Related queries:** myscorecard app not working; simple golf scorecard app; myscorecard premium.
- **Information gain:** no dated free vs paid comparison for golfers who only want the score. State the last update date from the App Store, and draw no conclusion about support from it.
- **Score:** impact 6, fit 7, search 5, resources 7. **To verify:** features, prices, and ads on its own site and listing.

### 42. What the GHIN app costs (was Golf Caddie vs GHIN)
- **Retargeted 2026-12-28** from "ghin app alternative" to "ghin app cost". Google's autocomplete suggests "ghin app cost", "ghin app cost per year", "is ghin app free", and "is ghin app worth it", and the site already showed once for "ghin app cost" (position 48).
- **Related queries:** do i need ghin to keep score; is the ghin app free; ghin membership cost by state.
- **Information gain:** the honest answer is "both": GHIN posts scores for a Handicap Index, Golf Caddie doesn't. Prices from six associations' own pages, side by side.
- **Score:** impact 6, fit 6, search 9, resources 7.

### 45 to 48. New comparisons, added 2026-12-21
- **Found by** checking the apps AI answers named in the October baseline, and the App Store search results, against the pages we have. Only ratings, update dates, and listing text were checked.
- **To verify before writing:** features by tier, prices, ads, Apple Watch support, and hardware needs, on each app's own site and listing.
- **Scores (impact, fit, search, resources):** #45 7, 7, 6, 7 (raised from 6.0 once its own site confirmed that scoring is a paid feature). #46 7, 7, 3, 7. #47 5, 8, 2, 7. #48 5, 6, 6, 6.
- **Re-scored 2026-12-28:** #46 6.6 → 6.2 (Google drops the "++", so its searches look like plain "golf gps"). #47 6.5 → 5.5 (no autocomplete suggestions for its name).
- **Checked 2026-12-28 (US listings):** Golf GPS++ v1.47: the watch needs Premium ($9.99 a month, $49.99 a year, or $149.99 for life); privacy label "Data Not Collected"; needs watchOS 9 and iOS 15.6. Lazy Guy's v2.3: Pro $9.99 once, free watch app, up to 6 players, says none of it needs a signal; needs watchOS 9 and iOS 15. MyScorecard: $12.99 a year, last update 2024-05-01, 6,712 ratings.

### 43. Free drops (cart path relief)
- **Score:** impact 4, fit 5, search 7, resources 8. Source: R&A Rule 16.1.

### 44. How to score best ball (four-ball)
- **Score:** impact 5, fit 5, search 7, resources 7. Source: R&A Rule 23. Keep it apart from #20 (scramble).

### 36, 39, and 40, drafted 2026-12-21
- **#39 Penalty areas:** R&A Rule 17.1b, 17.1c, 17.1d; Definitions (unmarked color is treated as red; known or virtually certain is at least 95% likely); Model Local Rule E-1 (dropping zone as an extra option).
- **#40 Unplayable ball:** R&A Rule 19.1, 19.2 and clarifications 19.2/1, 19.3 (two strokes outside the bunker); Rule 16.1 for free relief.
- **#36 Gimmes:** R&A Rule 3.2b, 3.3c, 21.1; Rules of Handicapping 3.1, 3.3 and clarification 3.3/1 (15 yards: add two or three). The often-quoted "5 feet, add one" guide wasn't found on randa.org, so the page doesn't cite it.

### 45, drafted 2026-12-21
- **#45 Blue Tees GAME** (blueteesgolf.com membership page, subscription terms effective 2026-08-01, Apple Watch page, help center, and US listing v1.19.1, checked 2026-12-21): Lite is free (front, center, and back GPS distances, hole views, course preview). Core, $49.99/yr, adds scoring, sharing a scorecard, plays-like yardages, club recommendations, hazards, shot tracking, and handicap posting. Intelligence, $79.99/yr after a 30-day trial that converts unless cancelled, adds Scout AI, satellite maps, and AI summaries. The watch app needs any premium plan or trial. Requires iOS 16.6 and watchOS 10.6.
- **Left out:** whether live leaderboards are free. Blue Tees' blog says yes, its plan table says no.
- **For the battery guide, if the owner wants a sourced number:** Blue Tees' Apple Watch page says GPS uses 30% to 50% of the watch battery over 18 holes (Series 6 and later). Not used anywhere yet.

### 42, 49, and 50, drafted 2026-12-28
- **#49 Apple Watch models** (17 US App Store listings and Apple's watchOS guides, read 2026-12-28). Minimum watchOS / iOS: Golf Caddie 10.6/17.6; 18Birdies, Arccos, Birdie, and Golfshot 10.0/17.0; GolfLogix and Hole19 10.0/18.0; Blue Tees 10.6/16.6; GameBook 10.6/15.0; GHIN 10.6/17.0; Golf Pad 9.0/16.0; TheGrint 9.0/16.6; SwingU and Lazy Guy's 9.0/15.0; Golf GPS++ 9.0/15.6; mScorecard 8.0/13.0; Golfonaut 26.0/18.0 (iOS 26 for the watch app). Garmin Golf lists no watch app. Newest watchOS each model runs: 27 for Series 9 to 12, SE 3, and Ultra 2 to 4; 26 for Series 6 to 8, SE 2, and the first Ultra; 10 for Series 4, 5, and the first SE; 8 for Series 3. Re-check the table each September, when Apple ships a new watchOS.
- **#50 Offline** (each app's own pages, checked 2026-12-28): Birdie "Keep score offline for 1–4 players"; Lazy Guy's "none of it needs a signal"; 18Birdies needs the round started with a connection; Golf Pad needs the course opened once (offline aerial maps are Premium); Golfshot and Hole19 need the course downloaded. **Left out:** TheGrint, SwingU, and GHIN (nothing found on their own pages), Arccos (not checked), and Siri with no signal (not tested).
- **#42 GHIN** (US listing v7.1.0 and the state associations' own pages, checked 2026-12-28): free download, "Contains: Advertising"; new users can post 54 holes free, then get an Estimated Handicap Range and 30 more days of posting; a Handicap Index and the full app need a membership. Adults: Minnesota $50, Arizona $55 online, Georgia $55, Massachusetts $60, Washington and Northern Idaho $60, Northern California $80 with auto-renewal. Enhanced GPS is a separate $49.99 purchase. usga.org and getahandicap.usga.org block automated reads, so the page names the second one without linking it. Re-check prices each January.
- **Owner content still needed (TODO in each page):** which SE generation the owner wears, with a photo (#49); an Airplane Mode test on the iPhone and watch (#50); posting one Golf Caddie round into GHIN, timed, with a screenshot (#42).

### 51. What Golfonaut costs
- **Related queries:** golfonaut free vs paid; golfonaut private club; golfonaut review.
- **Score:** impact 7, fit 8, search 4, resources 8.
- **Checked 2026-12-28 (listing v3.4.1, golfonaut.io):** needs watchOS 26; since version 3.4.0 it also records rounds on iPhone alone. In-app purchases: Annual $19.99, $39.99, and $59.99; Monthly $3.99, $6.99, and $9.99; 6-monthly $29.99 and $39.99; Weekly $7.99; Membership $1.99. Private Club adds front and back distances, swing speed, net scores, stats, and 3D replays.
- **Why it waits:** its terms say "A subscription is required to use it", while its FAQ and comparison page say distance to the green and the scorecard are free, and the listing doesn't say which price belongs to which plan. The owner can settle it in five minutes: install it, start a round without paying, and note what's locked and what the plans cost.

### 52. Golf Caddie vs mScorecard
- **Related queries:** mscorecard premium; mscorecard apple watch; mscorecard review.
- **Score:** impact 7, fit 8, search 5, resources 7.
- **Checked 2026-12-28 (US listing v9.1.11, id636983375, 444 ratings):** free standard version; Premium $3.99 a month, $17.49 for 6 months, or $23.49 a year (cheaper entries, $2.99 and $14.99, are also listed); "Contains: Advertising"; strokes, putts, fairways, greens in regulation, and penalties for up to five players; handicap index; GPS; Apple Watch app (watchOS 8, iOS 13). **To verify on its own site:** what Premium adds, whether it removes ads, and whether watch scoring is free.

### 53. Apps that keep your club distances
- **Related queries:** golf club yardage app; golf club distance tracker app; golf club distance chart app.
- **Score:** impact 7, fit 8, search 7, resources 8.
- **Careful:** #11 owns how to measure your distances. This page is only about which app keeps the numbers; link the two. Golf Caddie's list is typed in, free on iPhone, and shows on the watch with Pro. Verify every other app on its own listing.

### 54. Digital golf scorecard: paper, phone, or watch
- **Related queries:** digital golf scorecard app; electronic golf scorecard; digital golf score counter.
- **Score:** impact 8, fit 9, search 6, resources 6 (risk of overlap with the home page).
- **To verify:** the Rules of Golf definition of a scorecard and what the Committee decides about electronic cards (randa.org), plus one association's digital scoring policy.

### 55. Golf app for beginners
- **Related queries:** best free golf app for beginners; best golf tracking app for beginners.
- **Score:** impact 7, fit 7, search 8, resources 6.
- **Careful:** #2 owns how to keep score, #30 owns which stats to track. This page is about choosing the app, and says plainly when a free GPS app is the better first download.

## Topic clusters and internal links

- **Scoring on iPhone and Apple Watch** (product, commercial): #1 without GPS, #4 no account, #3 best apps, #49 watch models, #50 offline. Links to the app page and to each other.
- **Alternatives** (comparison): #16 TheGrint and #9 18Birdies (published 2026-11-03), #8 Arccos and #19 prices (drafted 2026-11-08; #19 links to all vs pages), #6 Golfshot, #22 Hole19, #27 Golf Pad and #26 Birdie (drafted 2026-11-30), #28 SwingU, #35 GameBook, #45 Blue Tees, and #42 GHIN cost, with #29 no ads as the checklist page that links to every vs page. Follow-up: once #8 and #19 are live, add a link to #19 from the TheGrint and 18Birdies guides (body copy change, show before → after). Each links to #3 once it exists, and to the app page. Once 2 or more are published, add an "alternatives" section to #3.
- **Golf scoring basics** (informational): #2 keep score, #5 track putts, #10 Stableford, #7 handicap. #2 is the hub: it links to #5, #10, and #7, and each links back to #2. Mention Golf Caddie in a short "track it in an app" section, never as the point of the page.
- **Guides hub:** live at `/apps/golf-caddie/guides/` (added 2026-11-08, SEO audit), with a "Guides" breadcrumb level on every guide. New guides land under "More guides" until their slug is added to a topic group in `apps/golf-caddie/guides/index.html`.

## Done

| Topic | Page | Published |
|---|---|---|
| Blue Tees GAME cost | /apps/golf-caddie/guides/golf-caddie-vs-blue-tees/ | 2026-12-22 |
| Ball in a penalty area (water) | /apps/golf-caddie/guides/penalty-area-water-hazard-score/ | 2026-12-22 |
| Unplayable ball | /apps/golf-caddie/guides/unplayable-ball-score/ | 2026-12-22 |
| Do gimmes count in golf | /apps/golf-caddie/guides/do-gimmes-count-in-golf/ | 2026-12-22 |
| Golf Caddie vs Golf GameBook | /apps/golf-caddie/guides/golf-caddie-vs-golf-gamebook/ | 2026-12-15 |
| Lost ball or out of bounds | /apps/golf-caddie/guides/lost-ball-out-of-bounds-score/ | 2026-12-15 |
| Golf Caddie vs SwingU | /apps/golf-caddie/guides/golf-caddie-vs-swingu/ | 2026-12-08 |
| Stableford scoring explained | /apps/golf-caddie/guides/stableford-scoring-explained/ | 2026-12-08 |
| What is a good golf score | /apps/golf-caddie/guides/what-is-a-good-golf-score/ | 2026-12-08 |
| Golf Caddie vs Birdie | /apps/golf-caddie/guides/golf-caddie-vs-birdie/ | 2026-12-01 |
| Golf scorecard app with no ads | /apps/golf-caddie/guides/golf-scorecard-app-no-ads/ | 2026-12-01 |
| Golf Caddie vs Golf Pad | /apps/golf-caddie/guides/golf-caddie-vs-golf-pad/ | 2026-12-01 |
| What circles and squares mean on a golf scorecard | /apps/golf-caddie/guides/golf-scorecard-circles-and-squares/ | 2026-11-25 |
| Log golf as a workout on Apple Watch | /apps/golf-caddie/guides/apple-watch-golf-workout/ | 2026-11-25 |
| Export golf scores to a spreadsheet | /apps/golf-caddie/guides/export-golf-scores-spreadsheet/ | 2026-11-25 |
| Keep golf score from your iPhone Lock Screen | /apps/golf-caddie/guides/golf-scorecard-lock-screen/ | 2026-11-17 |
| Golf scorecard app for 9 holes | /apps/golf-caddie/guides/golf-scorecard-app-9-holes/ | 2026-11-17 |
| Golf Caddie vs Hole19 | /apps/golf-caddie/guides/golf-caddie-vs-hole19/ | 2026-11-17 |
| Golf Caddie vs Golfshot | /apps/golf-caddie/guides/golf-caddie-vs-golfshot/ | 2026-11-15 |
| Golf Caddie vs Arccos | /apps/golf-caddie/guides/golf-caddie-vs-arccos/ | 2026-11-09 |
| What golf apps cost in 2026 | /apps/golf-caddie/guides/golf-app-prices-compared/ | 2026-11-09 |
| How to find your club distances | /apps/golf-caddie/guides/how-to-find-your-club-distances/ | 2026-11-09 |
| Golf Caddie vs TheGrint | /apps/golf-caddie/guides/golf-caddie-vs-thegrint/ | 2026-11-03 |
| Golf Caddie vs 18Birdies | /apps/golf-caddie/guides/golf-caddie-vs-18birdies/ | 2026-11-03 |
| Apple Watch battery for a round of golf | /apps/golf-caddie/guides/apple-watch-battery-golf-round/ | 2026-10-27 |
| Keep score in golf with Siri | /apps/golf-caddie/guides/keep-score-in-golf-with-siri/ | 2026-10-27 |
| Golf scorecard app without a subscription | /apps/golf-caddie/guides/golf-scorecard-app-without-subscription/ | 2026-10-22 |
| How to keep score in golf | /apps/golf-caddie/guides/how-to-keep-score-in-golf/ | 2026-10-19 |
| Golf scorecard app with no account | /apps/golf-caddie/guides/golf-scorecard-app-no-account/ | 2026-10-19 |
| How to track putts | /apps/golf-caddie/guides/how-to-track-putts/ | 2026-10-19 |
| Apple Watch golf scorecard without GPS | /apps/golf-caddie/guides/apple-watch-golf-scorecard-without-gps/ | 2026-10-18 |
