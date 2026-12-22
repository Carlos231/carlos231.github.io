---
name: weekly-marketing
description: "Weekly marketing run for the Golf Caddie website. Use when the user says 'weekly marketing', 'run the weekly', 'this week's content', 'next week's posts', or asks to refill the content backlog, draft the next guides, and write the week's social posts. Reviews the latest SEO check results, refills content-backlog.md, drafts at least 3 guide pages, drafts 7 days of social posts in social/week-NN.md, and hands the changes over for the owner to commit and open a pull request. Never commits, pushes, or merges."
metadata:
  version: 1.0.0
---

# Weekly Marketing Run

One pass per week: check site health, measure what sends golfers to the App Store, ship at least 3 distinct pages with the highest-intent topics first, and move the listing and link work forward. Everything lands in the working tree for the owner to commit and open as one pull request. You never commit, push, or merge.

**Goal (owner decision 2026-12-21): App Store downloads, not traffic.** Judge the run on App Store taps, taps per page view, and clicks on high-intent pages. Impressions and total clicks are context, never the headline.

## Before you start

1. Read `marketing/fable-guide.md` first: its rules take priority over this skill and over StoRank's `seo-weekly` (owner decision 2026-12-07). Then read `CLAUDE.md`, `CONTRIBUTING.md`, `.agents/product-marketing.md` (voice, objections, Learnings), and `_data/golf_caddie.yml` (the only source for app facts).
2. Read `content-backlog.md`, the existing guides in `apps/golf-caddie/guides/`, and the latest `social/week-NN.md`, so you don't duplicate topics or posts.
3. Branch: work on the branch the owner has checked out. If it's `main`, stop and ask them to create one (suggest `git switch -c weekly-YYYY-MM-DD`). Never create, switch, or delete branches yourself. If `main` doesn't have `_layouts/guide.html` yet, the SEO setup hasn't merged: stop and point the user to "Merge day" in `marketing/runbook.md`.
4. Read `marketing/seo-tracking.md` for the current measurement window and anything the owner asked to hold.
5. Check the live App Store version (`https://itunes.apple.com/lookup?id=6760603837&country=us`). Only write about features in that version. Features with `since:` equal to `_data/golf_caddie.yml` `upcoming_version` are unreleased: don't mention them in guides or social posts. If the live version equals `upcoming_version`, tell the user the release-day flip is due (release-update skill).

## Step 1: Review the latest SEO checks

Get the most recent **SEO checks** run (`.github/workflows/seo-checks.yml`):
- With `gh` installed: `gh run list --workflow "SEO checks" --limit 1`, then `gh run view <id>` for the summary and `gh run download <id> -n lighthouse-reports` for the reports.
- Without `gh`: `curl -s "https://api.github.com/repos/Carlos231/carlos231.github.io/actions/runs?per_page=5"` gives the latest run's status and URL. Ask the user to paste the Lighthouse table from the run summary if you need the scores.
- If there's no run yet (the workflows only run once they're on `main`), say so and skip to Step 2.

Then:
- **lychee failures:** fix broken internal links in this PR. For broken external links, replace the link or remove it, and note it in the PR.
- **Lighthouse:** compare scores to last week (record them in the PR body). Flag any category that dropped 5+ points or sits below 90 for SEO or accessibility. Fix small, clear issues (missing alt text, contrast, heading order). List anything bigger as a follow-up; don't start a redesign.

**Search Console comes from StoRank** (`../storank`, owner decision 2026-11-30). Use its tools and skills; don't write your own Search Console scripts:
1. From `../storank`, first run `node src/cli.js seo-confirm --site golf-caddie-site` (read-only `gh`; marks fixes from merged PRs as shipped so the brief can measure them). Then load the key the way its `scripts/weekly.sh` does (`GSC_SERVICE_ACCOUNT` from `~/.config/storank/gsc.json`) and run `node src/cli.js seo-collect --site golf-caddie-site` and `node src/cli.js seo-brief --site golf-caddie-site`.
2. Follow StoRank's `seo-weekly` skill (`../storank/.claude/skills/seo-weekly/SKILL.md`) with that brief: at most ~8 small fixes in this repo, each logged with `seo-log --pending`, and its report in `../storank/reports/`. Don't run git in `../storank`. Fable's guide limits it: skip any page changed in the last 21 days (check `git log -1 --format=%cs -- <file>` and `last_modified_at`), and list rewrites of live copy as before → after proposals for the owner's OK instead of making them.
3. Record the totals and anything held in `marketing/seo-tracking.md`, and use the brief's queries when re-scoring the backlog in Step 2.

**Intent scorecard**, every run, at the top of the report and in `marketing/seo-tracking.md`:
- App Store taps and taps per page view since the last GoatCounter export, by page type.
- Clicks and impressions by page type from the StoRank snapshot, with each type's share: comparison and price pages; app-feature pages; home, app, and help; general golf. Compare with the 2026-12-21 row.
- If high-intent pages lose share or clicks two runs in a row, say so first and give this week's pages to high-intent topics first.

**Fable checkpoints** (`marketing/fable-guide.md`), every run:
- **Downloads first.** Ask the owner for a fresh GoatCounter export (saved outside the repo) if the last one in `seo-tracking.md` is more than two weeks old, and rank pages and page types by App Store taps per view (event names `app-store-<placement><page url>`). Taps outrank impressions when re-scoring the backlog.
- **Google updates.** Before judging any page, read Google's log (`https://status.search.google.com/incidents.json`). If a core update ran inside the window, say so, and don't judge or rewrite a page on that data until a full week after the update ends (Google's own advice). Recent ones: Nov 10 to 24 and Dec 2 to 18, 2026; another is announced for January 2027.
- **Top fixes still open.** Check the status table in `fable-guide.md`. Remind the owner of any open item ranked above site work (the App Store listing; one backlink a week) and update the table with what they say.
- **8-week decision (about 2027-01-09).** On the first run after that date, compare indexed pages with the 2026-11-30 count (18 of 24). If it hasn't grown, Fable's rule is to stop editing pages and put the effort into links: say so and skip Step 3.
- **Held items.** Re-propose anything `seo-tracking.md` lists as held once its 3–4 weeks have passed (for example the circles-and-squares title, around 2026-12-22).

## Step 2: Refill content-backlog.md (content-strategy skill)

Use the **content-strategy** skill (and the **competitors** skill for any "vs" or "alternatives" topic).

- Keep **at least 10 open topics**, with at least 4 of them high-intent (Commercial, Comparison, or a feature only an app can answer). Mark topics that shipped as `published` with their URL, and keep the table in the order set by the **Order rule** at the top of `content-backlog.md` (customer-facing Commercial/Comparison topics first, then informational; published rows at the bottom). New topics go into their group by score.
- If `content-backlog.md` doesn't exist yet, create it with the table below.
- Each topic needs a target query, search intent, a one-line angle, and a priority score (content-strategy weights: customer impact 40%, content-market fit 30%, search potential 20%, resources 10%).
- Take ideas from: `marketing/ai-visibility.md` prompts where we're absent, Lighthouse/lychee issues, objections and Learnings in the product-marketing doc, and questions golfers really ask (search `site:reddit.com` threads in r/golf and r/AppleWatch).
- **Information-gain gate:** before a topic goes in, write one sentence on what our page will add that the current top results don't. No sentence, no topic.
- No mass-generated or near-duplicate topics (e.g. one page per course or per watch model). Every topic must be useful to a golfer on its own.

Backlog table format:

```markdown
| Priority | Topic | Target query | Intent | Angle (what we add) | Score | Status | Page |
|---|---|---|---|---|---|---|---|
| 1 | ... | ... | Informational / Commercial / Comparison | ... | 8.2 | open / drafted / published | /apps/golf-caddie/guides/<slug>/ |
```

## Step 3: Draft at least 3 pages

Draft **at least 3 pages a week** (owner decision 2026-12-21), taken from the top of the backlog: high-intent topics first, general golf topics to fill the rest. At most 2 comparisons in one week, so the set doesn't turn into look-alikes (Fable's guide). Each page must answer a search no existing page answers, and look and read unlike its neighbours. If a topic fails that, swap in the next one instead of shipping a near-duplicate. Every run also moves Fable's two open items: the App Store listing and this week's link (name one place from `marketing/backlink-drafts.md` and hand over text ready to paste).

Before writing, check the **keyword map** in `content-backlog.md`. The home page owns the stroke and putt counter searches, the app page owns "simple golf scorecard app" and "golf scorecard app for Apple Watch", and each guide owns its own query. If a topic overlaps an existing page, improve that page instead (and use `redirect_from:` if you merge two).

1. Copy `apps/golf-caddie/guides/_template.md` to `apps/golf-caddie/guides/<slug>.md` and follow the rules in its header. Fill in all front matter: `permalink: /apps/golf-caddie/guides/<slug>/`, `image: /assets/og/<slug>.png`, `description` of 150–160 characters, and `date` and `last_modified_at` set to today.
2. `answer`: a direct 40–60 word answer to the target query.
3. Body: each H2 is a question phrased the way golfers ask it, followed by a 40–60 word direct answer, then detail (steps, examples, tables).
4. `facts` table where it helps (rules, scoring values, comparisons). `faq` with 3–5 real follow-up questions.
5. SEO format (seo-audit skill, on-page rules): `html_title` 50–60 characters, query first and brand last (see `.claude/skills/seo-audit/references/title-tags.md`); `description` includes the query and a reason to click; query in the first 100 words; no target query that another page already owns (keyword map in `content-backlog.md`).
6. Strong points: use the ranked Key differentiators (Differentiation) and the say-it-once Learning in `.agents/product-marketing.md`. Use the one that matches the page's topic in the body; the layout's author note already tells the product story, so don't repeat it. No battery claims outside the battery guide. Put exactly one `{% include download-cta.html text="…" %}` after the first section (no prices in `text`); the layout adds the App Store badge at the bottom, and both use the guides campaign link.
7. Internal links: to the app page and to 1–3 related guides (in the body and in `related`). Only link to pages that exist. Then link the new guide **in**: from at least 3 other guides (add a link to words that are already there where you can, and show the owner each before → after), and add its slug to a topic group in `apps/golf-caddie/guides/index.html`.
8. Mention Golf Caddie where it genuinely helps the reader. The guide must stand on its own without the app.
9. Owner content: wherever a real screenshot, a user quote, or a measured test would make the page first-hand, add a `{% comment %}TODO(owner): …{% endcomment %}` block saying exactly what's needed. Never fill the gap with invented material.
10. Comparisons: don't paste the free and Pro feature lists. Use one sentence and link to `{{ gc.urls.page }}#pricing`. End the page with a dated `<small>Sources, checked …</small>` line; keep competitor links there, not in the tables.
11. Social image: run `node marketing/tools/og-image.mjs` (it makes `assets/og/<slug>.png` from the title).

Facts and evidence:
- App facts come only from `_data/golf_caddie.yml`. In the body, use `{{ site.data.golf_caddie.pricing.pro_price }}` and similar variables instead of typing values. Front matter can't use variables, so keep prices out of `answer` and `faq` where you can.
- Golf rules and handicap facts: cite the primary source (USGA / R&A Rules of Golf, World Handicap System) and link it.
- Competitor facts (competitors skill, Evidence Discipline): check their official site this week, write "as of <Month YYYY>", acknowledge their strengths, and never write "doesn't have X" unless their docs confirm it. If you can't verify a claim, leave it out.
- Never invent stats, quotes, testimonials, or ratings.

Mark each drafted topic `drafted` in the backlog with its URL.

## Step 4: Draft 7 social posts (social skill)

**Skip this step unless the owner says they're posting on social.** As of 2026-11-16 they aren't, so don't create a `social/week-NN.md` file; say in the report that the step was skipped.

Use the **social** skill. Create `social/week-NN.md`, where `NN` is one more than the highest existing week file (`week-01` if none). One post per day, Monday to Sunday, mostly promoting this week's pages, with the app as the natural next step.

For each day write:
- **Angle:** one line (which page, which golfer problem).
- **X:** max 280 characters including the link. At most 1–2 hashtags.
- **Threads:** max 500 characters, at most 1 topic tag.
- **Instagram / TikTok caption:** up to about 150 words, 3–5 hashtags, ending with a soft CTA ("link in bio").
- **Video hook idea:** the first 3 seconds, as visual + spoken line + on-screen text, plus a 15–30 second outline. Ideas must be things one person can film on a phone on the course.
- **Link:** the guide or app page URL. Don't create new App Store campaign tokens. Use the site URL, or the existing download link if asked.

Rules from the social skill: no AI tells (no "it's not X, it's Y", no negation lists, no "Say goodbye to", no em dashes, no broetry, no engagement bait, no emoji bullets). Specific golf moments over generic hype. First person as the indie developer is fine and on-voice.

The user posts these manually. Don't schedule or publish anything.

## Step 5: Check, then hand over (the owner commits, pushes, and opens the PR)

The owner commits, pushes, and opens every pull request (owner decision 2026-12-07). Never run `git commit`, `git push`, or `gh pr create`, even at the end of a weekly run.

1. Run the checklist in `CONTRIBUTING.md` for the new pages, then build and check locally (`marketing/tools/README.md`): `build-local.sh`, `check-site.py` (must report 0 failures), and `screenshots.mjs` for each new or changed page. Look at the phone and desktop screenshots yourself, and give the owner the paths.
2. Leave every change in the working tree and suggest logical single-line commits, with the exact files for each. For example:
   - `Fix broken links from weekly SEO check`
   - `Refill content backlog`
   - `Add <topic> guide` (one commit per page)
   - `Draft week NN social posts`
3. Give the PR title (`Weekly marketing YYYY-MM-DD`) and the PR body to paste.
4. Once the owner says the PR is open, link this week's StoRank fixes to it: from `../storank`, `node src/cli.js seo-stamp --site golf-caddie-site --pr <url>`.
5. **Never merge.** The user reviews and merges.

PR body:
- SEO check summary: lychee result, Lighthouse scores vs last week, fixes made, follow-ups.
- Backlog changes: topics added, published, and re-prioritized.
- New pages: URL, target query, and the information-gain sentence for each.
- Social: link to `social/week-NN.md`.
- Unverified or open questions (competitor claims you left out, facts to confirm).
- On the first run of the month: a reminder to run `marketing/ai-visibility.md`.

## Report to the user

Keep it short: the suggested commits and PR body, the pages drafted, the backlog changes, the SEO check findings, and anything that needs their decision. Don't paste full files.
