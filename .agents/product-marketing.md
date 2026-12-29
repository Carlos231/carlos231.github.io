# Product Marketing Context

**Document version:** v20
**Last updated:** 2026-12-28

## Product Overview
**One-liner:** The simple golf scorecard for iPhone and Apple Watch, built to last all 18 holes. No account, no GPS, no social feed, no AI, no subscription.
**What it does:** Golf Caddie tracks strokes, putts, and penalties hole by hole and shows your score vs par as you play. You can score with a tap on iPhone, from your wrist on Apple Watch, by voice with Siri, or from the Lock Screen with a Live Activity. Rounds stay in your own iCloud account.
**Product category:** Golf scorecard app / golf score tracker (App Store: Sports, secondary Health & Fitness).
**Product type:** Consumer iOS + watchOS app.
**Business model:** Free download with unlimited rounds on iPhone, including stats, scorecard sharing, CSV export, club distances, and Apple Health workouts. Golf Caddie Pro is a one-time $2.99 in-app purchase that unlocks the Apple Watch app (scoring and club distances), Siri, and Live Activity. 14-day free Pro trial, no credit card required. No subscription, no ads.

**Facts (keep in sync with the site and App Store):**
| Fact | Value |
|------|-------|
| App name | Golf Caddie - Simple Scorecard |
| App Store ID | 6760603837 |
| Developer | Carlos Lopez-Molina (independent) |
| Requirements | iOS 17.6 or later; Apple Watch optional, watchOS 10.6 or later (Series 4 and newer, every SE, every Ultra; checked 2026-12-28) |
| Free tier | Unlimited rounds (no limit in code), stats, scorecard sharing, CSV export (v1.5.3), club distances on iPhone, Apple Health "Save Summary" workouts (verified in app source 2026-10-18) |
| Pro ($2.99 once) | The whole Apple Watch app (scoring, club distances, live Health workout), Siri (8 shortcuts), Lock Screen/Dynamic Island Live Activity. Without Pro the Watch shows "Trial Ended · Unlock Watch on your iPhone" (verified in app source 2026-10-18) |
| Pricing by country | $2.99 is the US price; other countries pay the equivalent App Store price in local currency |
| Trial | 14 days (`GolfShared.trialDays`), started in-app, stored in iCloud; no App Store purchase, so no card |
| Watch without iPhone | Scores on the watch with the iPhone left in the golf bag, then syncs (owner-confirmed 2026-11-08). Out of range, changes are queued and sync on reconnect (app REQUIREMENTS §4.1). Rounds can start on the watch (Quick Start). Trial, club distances, pars, and settings are set on the iPhone |
| Siri phrases (exact) | "Start a quick round in Golf Caddie" (18 holes; "Start a front 9 holes / back 9 holes round in Golf Caddie"), "Add a stroke / Add a putt / Add a penalty in Golf Caddie", "Next hole in Golf Caddie", "What hole am I on in Golf Caddie", "What is my score / round score in Golf Caddie", "What is my hole score in Golf Caddie" |
| App source | `../GolfStrokeCounter` (sibling folder of this repo) (Siri: `Logic/GolfIntents.swift`; Pro gating: `StoreKitManager.hasAccess`) |
| Download link (website) | `https://apps.apple.com/app/apple-store/id6760603837?pt=128660093&ct=Website&mt=8` |
| Support | carlosbuilds@icloud.com |
| Website | https://carlos231.github.io/apps/golf-caddie/ |

## Target Audience
**Target users:** Casual and regular recreational golfers on iPhone, many with an Apple Watch, who want to keep score without a bloated app. Core buyer: an Apple Watch golfer whose watch dies mid-round with the big GPS apps, and who wants only a scorecard: no social feed, no rangefinder, no AI, no subscription, no complicated stat tracking. These are the people searching for a "simple golf scorecard" and the ones who download and buy Pro.
**Decision-makers:** The golfer themselves (B2C, impulse-priced).
**Primary use case:** Keep an accurate score during a round with as little phone time as possible.
**Jobs to be done:**
- Keep score for my round quickly so I can focus on golf
- Know where I stand vs par during the round
- Look back at my rounds and see if I'm improving
**Use cases:**
- Weekend 18 or a quick 9 after work (Front 9 / Back 9 Quick Start)
- Scoring from the wrist without taking the phone out
- Scoring by voice while walking or riding in a cart
- Courses with poor signal
- Sharing a scorecard image with friends after the round
- Exporting rounds to a spreadsheet or an AI assistant for analysis

## Personas
Not applicable (single-user B2C purchase).

## Problems & Pain Points
**Core problem:** Popular golf apps are built around GPS, course databases, social feeds, AI features, and subscriptions. A golfer who just wants to keep score has to create an account, wait for GPS, dismiss upsells, and watch their Apple Watch battery run out before the round ends.
**Founder story (owner, 2026-11-08, first-hand):** "Big apps may offer the watch free. My watch battery would never last the full round. I also didn't want any social aspect, ranges, AI bloat, subscriptions, and complex scorecards/tracking." Built and tested on an Apple Watch SE; Golf Caddie lasts all 18 holes on it (owner-confirmed). Use it as the developer's own experience ("on my Apple Watch SE"), never as a lab figure, and no battery percentages. Owner's point: if it lasts on the SE, it should last on newer watches too. Supported by Apple's ratings (SE 3 up to 18 hours, the shortest of the current lineup; Series 12 up to 24; Ultra 4 up to 50; apple.com/watch/battery, checked 2026-11-08). Say newer Series and Ultra models have more to spare, not that every watch lasts longer (older models and worn batteries vary).
**Why alternatives fall short:**
- Full-featured apps need an account and often a subscription for the features people want
- GPS and course syncing drain battery and fail without signal
- Paper scorecards get wet, lost, and can't show trends
- Generic notes or counter apps don't know par, putts, or penalties
**What it costs them:** Phone time during the round, battery, recurring subscription fees, and attention.
**Emotional tension:** "I came here to play golf, not to manage an app."

## Competitive Landscape
*Competitor facts below are unverified positioning notes. Verify each on the competitor's own site and date it before using it in public copy (Phase 4).*
**Direct (full-featured):** Arccos, Golfshot, 18Birdies, TheGrint. Full-featured golf apps with GPS, course maps, and stats. Fall short for this audience because they're heavier than needed: account sign-up, GPS-first design, and premium tiers on subscription. **Verified on official sites 2026-11-02 (US):** TheGrint Pro $59.99/yr, 7-day trial; phone scoring free, "on the watch, any score tracking requires Pro"; GPS free on 40,000+ courses; US Handicap ID linked or bought in-app. 18Birdies Premium $99.99/yr or $19.99/mo (7-day trial), $7.99/wk; free tier includes GPS, handicap tracking, multi-player scoring, and Apple Watch scoring. Golfshot Pro $79.99/yr (Champions $99.99); Apple Watch GPS yardages and scoring are free per its Oct 8, 2026 blog (https://golfshot.com/blog/do-you-need-a-golf-watch-or-just-a-golf-app) and facts page; Pro adds Auto Shot Tracking and Auto Putt Tracking (Apple Watch Series 8+), Strokes Gained, and Green Maps. Its App Store description (checked 2026-11-08) still lists Apple Watch scoring under Pro, so treat watch scoring as free and mention the discrepancy once. The same blog says an Apple Watch gets through "a full round; charge nightly." Arccos verified 2026-11-08 ($199.99/yr after the first year included with its hardware). Hole19 verified 2026-11-16: free GPS on 42,000+ courses, scorecard, social network, and leaderboards; Premium (site lists €69.99/yr or €14.99/mo, US price not verified) adds full watch scoring, stats, shot tracking, and removes ads; a higher Intelligence tier adds an AI caddie; requires iOS 18.0+. Account requirements weren't stated on any of these pages, so don't claim them. Golf Pad verified 2026-11-30: free GPS on 43,000+ courses and scoring for up to 4 golfers with putts, penalties, fairways, and sand saves; free version "Contains: Advertising"; Premium $29.99–$49.99 a year (yearly, auto-renews, 14-day trial) adds green maps, Strokes Gained, handicap posting, and no ads; its website and App Store listing disagree on whether watch scoring needs Premium. SwingU verified 2026-12-07 (swingu.com and its listing): GPS, a scorecard with score and putts, a handicap estimate, and Apple Watch scoring for a group are free; Plus $59.99 a year and Pro $99.99 a year add an AI caddie, green maps, games, an enhanced scorecard with penalties, and strokes gained; "Contains: Advertising" and location and identifiers used to track. Blue Tees GAME verified 2026-12-21 (membership page, terms, Apple Watch page, listing): the free Lite plan has GPS distances but no scoring; Core is $49.99 a year and adds scoring; Intelligence is $79.99 a year and adds an AI caddie; the watch app needs a paid plan or trial. Ads on the US App Store (2026-11-30): "Contains: Advertising" on Golfshot, Golf Pad, Hole19, SwingU, and TheGrint, not on 18Birdies. GHIN verified 2026-12-28 (its listing and six state associations' pages): a free download with advertising; new users can post 54 holes and then keep posting for 30 days; a Handicap Index needs an association membership, $45 to $80 a year for adults where we checked. Golf Caddie doesn't replace GHIN or connect to it, so say "use both". Golfonaut (checked 2026-12-28): its watch app needs watchOS 26; its site lists the distance to the middle of the green, shot recording, and scoring as free, and the rest under Private Club, a subscription whose current price it doesn't state. Offline (each app's own pages, 2026-12-28): 18Birdies, Golf Pad, Golfshot, and Hole19 work with no signal once the round or course is loaded.
**Direct (indie, scoring-first):** Birdie — Simple Golf Scorecard (verified 2026-11-30: free download with two complete rounds, then Birdie Pro $4.99 once; 1 to 4 players; Apple Watch app included; optional net scores; no GPS, no account, no ads; privacy label lists anonymous usage and diagnostics data; the App Store shows it in "You Might Also Like" on Golf Caddie's listing). It's the closest match: say plainly that Birdie scores a group and Golf Caddie scores one golfer with putts and penalties, from the watch, Siri, or the Lock Screen. SwipeScore (free, $4.99 one-time upgrade, Apple Watch companion, no GPS), Memo Score ($0.99, Watch scorecard), GolfRSS (free, iPhone + Watch). Lazy Guy's Golf Scorecard (listing, 2026-12-28): Pro $9.99 once, free watch app, up to 6 players, needs no signal. mScorecard (listing, 2026-12-28): free with ads, Premium $3.99 a month or $23.49 a year, up to five players. Same niche and similar pricing model, so "no subscription", "no GPS", and "works offline" alone don't set us apart from these. (SwipeScore, Memo Score, and GolfRSS from App Store listings and developer descriptions, 2026-10-18; verify before naming them in public copy.)
**Secondary:** Apple Watch golf GPS apps, built-in scorecards in course booking apps. Fall short because scoring is secondary to rangefinding or booking.
**Indirect:** Paper scorecard, Notes app, a tally counter. Fall short because they're slow, error-prone, and don't track putts, penalties, or trends.

## Differentiation
**Key differentiators** (ranked; re-ranked 2026-11-14 after the owner said battery is not a strong point):
1. **Just a scorecard.** A simple stroke and putt counter with score vs par. No social feed, no GPS maps or rangefinder, no AI features, no complicated stat tracking. Open it and start a round in seconds (Quick Start).
2. **Score without your phone in your hand.** From the wrist on Apple Watch, by voice with 8 Siri shortcuts, or from the Lock Screen with a Live Activity. The one App Store review so far praises the Lock Screen.
3. **Pay once.** Free on iPhone with unlimited rounds; Pro (Apple Watch, Siri, Live Activity) is a one-time $2.99 (US) after a 14-day trial with no card. Nothing renews.
4. **Private.** No account, App Store label "Data Not Collected," rounds in the golfer's own iCloud, CSV export anytime.
5. **Reuse a course.** Copy a past round and its pars carry over, as the full 18, the Front 9, or the Back 9 (v1.5.3).

**Battery is a supporting detail, not a lead.** The app runs no GPS, and the owner's Apple Watch SE lasts 18 holes with it, but there is no measured test yet. Keep battery to the battery guide until the owner runs one (TODO in that guide).
**How we do it differently:** Scoring is the whole product. Everything else (stats, club distances, Health, export) supports the scorecard and stays out of the way.
**Why that's better:** Faster scoring, less phone time, no recurring cost, works without signal.
**Why customers choose us:** The app does nothing but keep score, and they can do it from the wrist, by voice, or from the Lock Screen. Pro costs less than one month of most golf app subscriptions (as of November 2026: 18Birdies $19.99/mo, Golfshot $14.99/mo, vs $2.99 once).
**What's actually distinctive (vs indie scorecards too):** the combination of no account + Apple Watch scoring + Siri voice scoring + Lock Screen Live Activity, all syncing, plus free CSV export and Apple Health. Lead with the combination, not with "no subscription" alone. Never claim to be the only no-subscription, no-GPS, or offline scorecard.

## Objections
| Objection | Response |
|-----------|----------|
| "Other golf apps' Apple Watch scoring is free." | Some are, but a free watch app doesn't help if the battery dies on the back nine. Golf Caddie runs no GPS, and on the developer's own Apple Watch SE it lasts all 18 holes. Pro is $2.99 once. |
| "No GPS means no yardages." | Golf Caddie is a scorecard, not a rangefinder. Keep your club distances in the app and use your watch's or course's yardage markers. Pair it with a GPS app if you need one. |
| "I'll have to pay eventually." | The iPhone scorecard is free forever with unlimited rounds. Pro is $2.99 once, after a free 14-day trial with no card. |
| "Will my data be lost without an account?" | Rounds are stored in your own iCloud account and can be exported as CSV anytime. |

**Anti-persona:** Golfers who want GPS rangefinding, hole maps, shot tracking, swing analysis, handicap services, or social leaderboards. Android users.

## Switching Dynamics
**Push:** Subscription fatigue, upsells, battery drain, slow GPS startup, account requirements.
**Pull:** Instant start, Apple Watch and Siri scoring, one-time price, privacy.
**Habit:** Existing round history in another app; habit of paper scorecards.
**Anxiety:** Losing stats history; whether a "simple" app is enough.

## App Store Listing
*Owner-provided 2026-10-18 (v1.5.3 metadata; live v1.5.2 has the same text minus the export line).*
**Title:** Golf Caddie - Simple Scorecard
**Subtitle:** Score Tracker for Apple Watch
**Keywords (92/100 bytes):** stroke,counter,scorekeeper,putt,par,birdie,offline,easy,shot,stats,round,card,keeper,18,siri
**Promotional text:** Keep your head in the game, not your phone. One tap to log a stroke, nothing else in the way. No account, no GPS.
**Description key lines:** "No account. No GPS. No social feed. Just open and play." / "the scorecard for golfers who'd rather watch their ball than their phone" / "Share a classic scorecard, with circles for birdies and squares for bogeys" / "PRO: $2.99 ONCE, YOURS TO KEEP" / "Try Pro free for 14 days. Nothing to cancel. When the trial ends, everything free stays free." / "Made by a solo developer who plays. Your feedback shapes every update."

## Customer Language
**How they describe the problem:**
- *None collected yet. Add verbatim phrases from App Store reviews, support emails, and Reddit threads as they come in. Do not invent quotes.*
**How they describe us:**
- "Great app for simply keeping score during your round. Love being able to edit the score using the lock screen so I can count my strokes accurately during play. Recommended!" (App Store review, Oct 19, 2026, reviewer 899DA; supplied by the owner. Ask before quoting it publicly.)
**Words to use:** stroke counter, putt counter, no AI, nothing you didn't ask for, simple, scorecard, keep score, strokes, putts, penalties, score vs par, from your wrist, hands-free, Lock Screen, one-time, no subscription, no account, no GPS, open and play, head in the game, yours to keep, nothing to cancel, solo developer who plays
**Words to avoid:** "platform," "AI-powered," "revolutionary," "ultimate," "best" (unless sourced), anything that implies GPS or handicap features the app doesn't have
**Glossary:**
| Term | Meaning |
|------|---------|
| Pro | One-time $2.99 unlock for the Apple Watch app, Siri, and Live Activity |
| Quick Start | Instant round with all holes set to par 4 (Front 9, Back 9, or 18) |
| Live Activity | Lock Screen / Dynamic Island scoring widget |
| Score vs par | Running total relative to par (e.g., +5) |

## Brand Voice
| Attribute | Means | Doesn't mean | Example line |
|-----------|-------|--------------|--------------|
| Plain | Short sentences, everyday golf words | Dumbed down or vague | "No account. No GPS. No social feed. Just open and play." |
| Golfer-first | Talks about the round, not the app | Golf jargon for its own sake | "The scorecard for golfers who'd rather watch their ball than their phone." |
| Honest | States limits and prices up front | Self-deprecating | "Unlock Pro forever for a one-time $2.99. No subscription, ever." |
| Calm | Confident, low-key | Hype, exclamation marks | "It's a read-only cheat sheet, so it never gets in the way of scoring." |

**Tone by context:**
- Support: direct steps, reassure that scores are safe
- Launch: what changed and why it helps on the course
- Errors: say what happened and the one thing to try
- Sales: price and simplicity first
- Social: first-person indie developer, specific on-course moments
**Terms we own:** "Simple Scorecard," "open and play"
**Never use (and why):** fake urgency or invented stats (trust is the product); "free" without saying what Pro costs (avoid bait-and-switch)

## Proof Points
**Metrics:** None to cite publicly yet. App Store had 2 ratings (5.0) on 2026-10-18; too few to cite. Never add `aggregateRating` to schema.
**Customers:** n/a
**Testimonials:** None yet. Collect with permission before using.
**Value themes:**
| Theme | Proof |
|-------|-------|
| Lasts the round | No GPS running; developer's Apple Watch SE lasts all 18 holes (first-hand, owner-confirmed 2026-11-08) |
| Simplicity | No account, no GPS, no social feed, no AI, Quick Start in seconds |
| Hands-free scoring | 8 Siri shortcuts; Apple Watch; Lock Screen Live Activity |
| Fair pricing | Free core app; $2.99 one-time Pro; 14-day trial, no card |
| Privacy | No data collection; iCloud storage (privacy policy) |

## Goals
**Business goal:** Grow App Store downloads through organic search (Google, Bing) and AI answer engines (ChatGPT, Perplexity, Claude, Gemini). No paid ads.
**Conversion action:** App Store download from the website (tracked with `ct=Website`).
**Current metrics:** Unknown; establish a baseline from App Store Connect and Search Console.

## Paid Ads (optional)
Not applicable. No paid ads.

## Learnings
*Decisions and tested lessons. Newest first. Keep it to about 20 active entries.*
| Date | Learning | Evidence | Applies to | Status |
|------|----------|----------|------------|--------|
| 2026-12-28 | Check Google's autocomplete before a topic goes into the backlog. Searches that name an app's cost or a device ("ghin app cost", "golf app for apple watch se") have steady demand; niche feature phrases ("offline golf scorecard", "one player scorecard") have little or none | Autocomplete checks on 2026-12-28; the Blue Tees cost guide got 277 impressions at position 7.1 in its first four days, more than any single-feature guide gets in 28 | content-backlog.md scoring, weekly-marketing runs | active |
| 2026-12-21 | Judge the site on App Store taps and high-intent clicks, not traffic. Publish at least three distinct pages a week, highest download intent first, at most two of them comparisons | Owner: "there's no point in getting clicks if no one is going to the app to download". Search Console: general golf pages went from 18% to 49% of impressions in three weeks while comparison and price pages fell from 74% to 45%; GoatCounter Dec 7–19: 34 views, 1 tap, none from guides | weekly-marketing runs, content-backlog.md, all new pages | active |
| 2026-11-30 | Within the download-intent order, comparison and app-cost pages earn the search traffic; single-feature pages ("Lock Screen", "Siri", "no account") rank but get few impressions. Score comparisons against big apps higher on search potential. Search Console data comes from StoRank's brief, and its `seo-weekly` skill decides title and meta fixes | Search Console via StoRank, Nov 15–29: prices guide 659 impressions, vs 18Birdies 154, vs Hole19 131, vs Arccos 110; Lock Screen 23, no subscription 22, no account 8, Siri 7; the circles-and-squares guide 249 in five days | content-backlog.md scoring, weekly-marketing runs | active |
| 2026-11-16 | Rank topics by how close the searcher is to downloading (app and feature searches first, informational golf topics last), and build every page from the template with the checks in `marketing/tools/` | Owner: after the 2026-11-14 redesign there was "a lot more activity"; asked for the same rules on every page and for topics that bring App Store clicks | content-backlog.md, weekly-marketing runs, all new pages | active (confirmed 2026-11-30: 1,627 impressions and 19 clicks in the two weeks after the redesign, against 338 and 3 in the two weeks before) |
| 2026-11-14 | Battery is not a lead point. Lead with simple scoring (stroke and putt counter), scoring without the phone in hand (Watch, Siri, Lock Screen), and pay once. No battery claims outside the battery guide until there is a measured test | Owner: "I don't think the battery is a strong point"; the one App Store review praises simplicity and the Lock Screen | All pages, App Store listing, social, outreach | active |
| 2026-11-14 | The home page and the app page have different jobs: home is the iPhone stroke and putt counter pitch; the app page is the Apple Watch and pay-once pitch; how-to help lives on its own page | Audit 2026-11-14 found both pages competing for the same queries and 800 words of help on the sales page | index.html, apps/golf-caddie/, apps/golf-caddie/help/ | active |
| 2026-11-14 | Stop adding look-alike guides while Google reports most pages as crawled but not indexed; consolidate, earn links, and publish at most one first-hand guide every two weeks | Audit 2026-11-14: 14 templated guides in four weeks on a new subdomain with almost no backlinks | weekly-marketing runs, content-backlog.md | retired 2026-11-16: the owner lifted the pause after activity rose following the redesign; the limit is now three distinct pages a run (see the 2026-11-16 row) |
| 2026-11-08 | Say each strong point once per page. The founder story appears only in the app page's "Why I built" section and the guide author box. Body copy and answer boxes use only the strong point that matches the topic. Download boxes carry the offer plus at most one strong point | Owner correction: the full list in every box read as redundant | Guides, app page, download boxes, social, App Store listing | active |
| 2026-11-08 | Lead with why the app exists: an Apple Watch scorecard that lasts all 18 holes, with no social feed, GPS, AI, subscription, or complicated tracking. Tell it as the founder's first-hand story (Apple Watch SE). The app page targets "simple golf scorecard app"; don't create a separate page for that query (seo-audit: no cannibalization; product page is the right format) | Owner: "This is what people are probably searching for and are the main customers that will download and buy" | App page, home, llms.txt, guides, social | retired 2026-11-14: the owner said battery is not a strong point (see the 2026-11-14 rows) |
| 2026-11-08 | Every guide sells Golf Caddie: lead the answer and tables with it and put a download button (`_includes/download-cta.html`) near the top of every guide. Within the skills' limits: keep competitor facts accurate, keep a short honest "who should stay with them" section (competitors skill), put competitor links in a sources line at the end, and keep about 2 of 7 weekly social posts as pure tips with no app pitch (social skill) | Owner: "written in a way so that user wants to download my app and not marketing for others"; goal is more clicks and referrals. Owner asked to follow the skills where they conflict, as they're more proven | Guides, comparison pages, social, weekly-marketing runs | active |
| 2026-10-22 | Publish customer-facing pages (people choosing an app: no subscription, battery, Siri, comparisons) before informational guides | Owner decision: the first four guides were mostly informational; downloads come from buyer-intent pages | content-backlog.md order, weekly-marketing runs | active |
| 2026-10-18 | Verify feature gating and Siri phrases in the app source before stating them; memory and the listing disagreed (Watch club distances, Siri count/phrasing) | Code showed the whole Watch app is Pro and 8 shortcuts with "What is" phrasing | Site copy, guides, social, data file | active (updated 2026-11-08: check the app's README/REQUIREMENTS first, source only if they're silent or conflict) |
| 2026-10-18 | Don't claim uniqueness on "no subscription" or "no GPS"; lead with the Watch + Siri + Live Activity + no-account combination | Phase 4 research found SwipeScore, Memo Score, GolfRSS in the same niche | All copy, comparison pages, social | active |
| 2026-10-18 | Keep the existing App Store provider token (`pt=128660093`) and campaign `ct=Website` on every download button | Owner decision; changing case or token splits App Analytics data | Website, all pages | active |

## Changelog
*Newest first. One line per revision: what changed and why.*
- v20 (2026-12-28) — Facts: minimum watchOS added. Competitive Landscape: GHIN verified for its cost guide; Golfonaut, mScorecard, Lazy Guy's, and offline claims checked. Learnings: check autocomplete demand before adding a topic.
- v19 (2026-12-21) — Learnings: judge on App Store taps; at least three distinct pages a week, highest intent first (owner decision). Competitive Landscape: Blue Tees GAME verified for its cost guide.
- v18 (2026-12-07) — Competitive Landscape: SwingU verified for its comparison page.
- v17 (2026-11-30) — Competitive Landscape: Birdie and Golf Pad verified, plus which apps' listings say "Contains: Advertising"; Learnings: first Search Console read (via StoRank) confirms the download-intent order and favors comparison pages.
- v16 (2026-11-16) — Learnings: publishing pause retired and topics ranked by download intent (owner decisions); Competitive Landscape: Hole19 verified.
- v15 (2026-11-14) — Differentiation re-ranked (simple scoring first, battery demoted to a supporting detail pending a measured test); first customer quote added; Learnings on page jobs and pausing look-alike guides (owner decisions after the 2026-11-14 audit).
- v14 (2026-11-08) — Competitive Landscape: Golfshot watch scoring treated as free (its Oct 2026 blog and facts page), with the App Store listing discrepancy noted; owner supplied the blog post.
- v13 (2026-11-08) — Facts: watch scores with the iPhone in the bag and syncs (owner-confirmed); out-of-range changes queue and sync on reconnect (app docs).
- v12 (2026-11-08) — Moved the ranked strong points into Differentiation and the say-it-once rule into Learnings, per the product-marketing skill's structure; removed the separate Strong points section added in v11; Why customers choose us now cites verified prices.
- v11 (2026-11-08) — Added ranked "Strong points" at the top with a say-it-once usage map, after the owner found the site repeating the full list in every box.
- v10 (2026-11-08) — Positioning: founder story (watch battery, no social/GPS/AI/subscription/complex tracking) becomes the core problem and first differentiator; new objection on free watch scoring elsewhere (owner decision).
- v9 (2026-11-08) — Learnings: content sells Golf Caddie first, with an early download button; competitor facts stay accurate but brief (owner decision).
- v8 (2026-11-02) — Competitive Landscape: TheGrint, 18Birdies, and Golfshot facts verified on official sites for the comparison guides; Golfshot watch-scoring tier flagged as conflicting.
- v7 (2026-10-22) — Learnings: customer-facing topics before informational (owner decision).
- v6 (2026-10-19) — v1.5.3 live on the App Store (CSV export, copy options, Back 9 copy fix); site flipped from hidden to visible.
- v5 (2026-10-18) — Facts corrected from app source (Watch app incl. club distances is Pro; Health Save Summary free; 8 Siri shortcuts with exact phrases; trial mechanics); added App Store Listing section and listing phrases to Customer Language.
- v4 (2026-10-18) — Competitive Landscape: added TheGrint and indie scoring-first apps (SwipeScore, Memo Score, GolfRSS) from Phase 4 research; Differentiation now leads with the feature combination; new Learning on uniqueness claims.
- v3 (2026-10-18) — Facts: owner confirmed Apple Health is free and $2.99 is the US price (equivalent local price elsewhere).
- v2 (2026-10-18) — Product Overview, Facts, and Glossary: owner confirmed stats, sharing, CSV export, and Watch club distances are free; Pro gates Apple Watch scoring, not the whole Watch app.
- v1 (2026-10-18) — Initial context.
