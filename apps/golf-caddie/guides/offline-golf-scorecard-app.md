---
title: "Offline golf scorecard app: how to keep score with no signal"
html_title: "Offline Golf Scorecard App: No Signal Needed | Golf Caddie"
description: "An offline golf scorecard app keeps your score with no cell signal. See what Golf Caddie, 18Birdies, Golf Pad, Golfshot, and Hole19 need before you tee off."
permalink: /apps/golf-caddie/guides/offline-golf-scorecard-app/
image: /assets/og/offline-golf-scorecard-app.png
date: 2026-12-28
last_modified_at: 2026-12-28

answer: >-
  Yes, you can keep score in a golf app with no cell service. An offline golf
  scorecard like Golf Caddie has no course to download, so you can start and
  score a round anywhere. GPS golf apps can work offline too, but the four we
  checked want the course loaded, or the round started, while you're connected.

faq:
  - q: "Does 18Birdies work offline?"
    a: "Partly. As of December 2026, 18Birdies says you can keep recording your score and see an illustrated map of each hole after you lose service, if the round started while you were connected. Starting a new round still needs a connection."
  - q: "Can I use a golf app abroad without roaming?"
    a: "Yes. With a GPS app, load the course on the hotel's Wi-Fi before you leave. A scorecard-only app doesn't need the course at all, so it works in any country with roaming turned off."
  - q: "Will I lose my score if the signal drops during the round?"
    a: "Not in Golf Caddie. Each tap is saved on your device first, so losing the signal changes nothing. For any other app, run the Airplane Mode test above before you rely on it."
  - q: "How do I set pars if there's no course to download?"
    a: "Type them from the card at the first tee, or use Quick Start, which sets every hole to par 4, and change a hole's par when you reach it. If you play the same course often, copy a past round and its pars carry over."

related:
  - title: "Apple Watch golf scorecard without GPS"
    url: /apps/golf-caddie/guides/apple-watch-golf-scorecard-without-gps/
  - title: "Golf scorecard app with no account"
    url: /apps/golf-caddie/guides/golf-scorecard-app-no-account/
  - title: "Which golf apps work on each Apple Watch"
    url: /apps/golf-caddie/guides/golf-app-apple-watch-se/

cta_heading: "Keep score where there's no signal"
---
{%- include golf-caddie-vars.html -%}

## Do golf apps work without cell service?

It depends on what they have to load. Your position comes from GPS satellites, which don't need a cell signal. The course map comes over the internet, so a GPS app needs it on your phone before the bars disappear. A plain scorecard has no map, so there's nothing to load.

{% include download-cta.html text="Keep score with or without a signal. There's no course to download." %}

Golf Pad, which makes a GPS app, puts it well: when one "doesn't work" in a dead zone, "it's almost always a map problem, not a location problem" ([Golf Pad](https://golfpadgps.com/news/do-golf-gps-apps-work-without-cell-service)). And dead zones are common. 18Birdies says nearly one in three golfers it asked run into trouble with service on the course occasionally or often ([18Birdies](https://18birdies.com/clubhouse/play/offline-mode)).

## Which golf apps keep score offline?

Two kinds. Plain scorecards need nothing loaded: {{ gc.short_name }}, Birdie, and Lazy Guy's Golf Scorecard all say they work without a signal. Some GPS apps do too, if you prepare: 18Birdies wants the round started while you're connected, and Golf Pad, Golfshot, and Hole19 want the course saved first.

| App | What works with no signal | Do this while you're connected |
|---|---|---|
| {{ gc.short_name }} | Starting and scoring a round | Nothing |
| [Birdie](/apps/golf-caddie/guides/golf-caddie-vs-birdie/) | Keeping score for 1 to 4 players | Nothing |
| Lazy Guy's Golf Scorecard | Its whole scorecard | Nothing |
| [18Birdies](/apps/golf-caddie/guides/golf-caddie-vs-18birdies/) | Your score, basic stats, and an illustrated hole map | Start the round |
| [Golf Pad](/apps/golf-caddie/guides/golf-caddie-vs-golf-pad/) | A course it has already saved | Open the course once (saved aerial maps are Premium) |
| [Golfshot](/apps/golf-caddie/guides/golf-caddie-vs-golfshot/) | Starting and saving rounds | Download the course |
| [Hole19](/apps/golf-caddie/guides/golf-caddie-vs-hole19/) | Its offline mode | Download the course |

We found no offline statement in what we read from TheGrint, SwingU, or GHIN, so test those yourself (steps below).

Want yardages too? A GPS app with the course saved ahead of time does more than a scorecard can. If you only want your score, pick one with no course data. Birdie keeps the card for a group, and {{ gc.short_name }} keeps yours, from your watch or the Lock Screen if you like: here's [how the two compare](/apps/golf-caddie/guides/golf-caddie-vs-birdie/).

## How do you keep score on the golf course when there's no cell signal?

Do the loading at home and the scoring on the course. Before you leave, open the app once and check that it can start a round without a connection. On the course, score as usual and ignore the signal bars. Send your card to friends when you're back in range.

This two-minute test tells you whether your app is ready:

1. **Load the course** while you're connected, if your app uses course data.
2. **Turn on Airplane Mode** in Control Center. Apple says it turns off [every radio except Bluetooth](https://support.apple.com/en-us/108785), so an Apple Watch can still talk to your iPhone. Make sure Wi-Fi is off too.
3. **Start a new round and score two holes,** with a putt and a penalty.
4. **Close the app and open it again.** Are both holes still there? If you score on a watch, does it show the same numbers?
5. **Turn Airplane Mode off** and delete the test round.

If the round won't start, begin it on the clubhouse Wi-Fi before you walk to the first tee, or keep score in a second app that doesn't need the course.

{% include screenshot.html file="05-quick-start" alt="Golf Caddie Quick Start sheet on iPhone with buttons for 18 Holes, Front 9, and Back 9" caption="Quick Start in Golf Caddie: pick 18, the front 9, or the back 9 and start scoring. No course search." %}

{% comment %}
TODO(owner): Airplane Mode test of Golf Caddie, about five minutes. Turn Airplane Mode on, start a round on the iPhone,
then try: scoring in the app, scoring on the watch, the Lock Screen buttons, and one Siri phrase. Write down what worked
and take a screenshot with the airplane icon showing. Siri isn't mentioned on this page because nobody has checked it offline.
{% endcomment %}

## Can you score on an Apple Watch with no signal?

Yes. In {{ gc.short_name }}, the watch keeps the score itself and syncs with your iPhone over Bluetooth, not the cell network. If the phone is out of range, the changes wait on the watch and sync when it's back. You don't need a cellular Apple Watch. The watch app is part of Pro.

That also means your iPhone can stay in the bag: see [how scoring works when you leave the phone behind](/apps/golf-caddie/guides/apple-watch-golf-scorecard-without-gps/#can-you-leave-your-iphone-in-the-golf-bag). Not sure your watch can run a golf app? Here's [which ones work on each Apple Watch](/apps/golf-caddie/guides/golf-app-apple-watch-se/).

## What still needs a connection?

Downloading the app, buying Pro, backing up to iCloud, and sending your scorecard to someone. The round itself needs nothing. In {{ gc.short_name }}, a round you score with no signal is saved on your iPhone and goes to your own iCloud once you're back online.

- **Before you leave home:** install the app on your iPhone and your watch, and open it once on each. If you want the watch, Siri, or the Lock Screen, start the free Pro trial or buy Pro on your iPhone now. See [what's free and what Pro adds]({{ gc.urls.page }}#pricing).
- **On the course:** nothing.
- **Back in range:** iCloud catches up without you doing anything. Now is the time to share the card or [export your rounds](/apps/golf-caddie/guides/export-golf-scores-spreadsheet/).

<small>Sources, checked December 28, 2026: 18Birdies' [Offline Mode page](https://18birdies.com/clubhouse/play/offline-mode) (August 2026) and [help article](https://help.18birdies.com/article/790-illustrated-map); Golf Pad's [article on cell service](https://golfpadgps.com/news/do-golf-gps-apps-work-without-cell-service) and help pages on [playing without internet](https://golfpadgps.com/help-article/will-golf-pad-work-without-an-internet-connection) and [offline maps](https://golfpadgps.com/help-article/offline-maps); [Golfshot's facts page](https://golfshot.com/facts-about-golfshot); [Hole19's blog](https://www.hole19golf.com/the-19th-hole/how-the-hole19-app-can-improve-your-game-and-save-you-time); the US App Store listings for [Birdie](https://apps.apple.com/us/app/birdie-simple-golf-scorecard/id6759264088) and [Lazy Guy's Golf Scorecard](https://apps.apple.com/us/app/lazy-guys-golf-scorecard/id529090818); and Apple on [Airplane Mode](https://support.apple.com/en-us/108785). Apps change, so test yours before you rely on it.</small>
