---
title: "Apple Watch battery for 18 holes: what drains it and how to make it last"
html_title: "Apple Watch Battery for a Round of Golf | Golf Caddie"
description: "Will your Apple Watch last 18 holes? What drains the battery during a round of golf, how Low Power Mode helps, and app settings that make it last longer."
permalink: /apps/golf-caddie/guides/apple-watch-battery-golf-round/
image: /assets/og/apple-watch-battery-golf-round.png
date: 2026-10-27
last_modified_at: 2026-11-24

answer: >-
  An Apple Watch can last a full round if GPS isn't running the whole time.
  Golf GPS apps track your location for four hours or more, and workout
  sessions keep the heart rate sensor busy. A scorecard-only app is light by
  comparison: on my Apple Watch SE, scoring with Golf Caddie lasts all 18
  holes.

faq:
  - q: "Does Golf Caddie use GPS on my Apple Watch?"
    a: "No. Golf Caddie never asks for your location, on the iPhone or the Watch. You enter strokes, putts, and penalties yourself, so there's no GPS running in the background."
  - q: "What happens to my score if my Apple Watch dies mid-round?"
    a: "Your iPhone and Apple Watch score the same round and sync as you play, so the holes you've already scored are on your iPhone. Keep scoring there, or from the Lock Screen if you have Pro."
  - q: "Should I turn on Golf Caddie's Health Full Session?"
    a: "Only if you want live heart rate and calories on the Watch during the round. The app's own setting notes it has the most impact on battery life. Save Summary still logs the round as a Golf workout when you end it, with no battery impact."
  - q: "Does Low Power Mode stop me keeping score?"
    a: "Apple's guide lists what Low Power Mode turns off: Always On Display, background heart rate and blood oxygen measurements, heart rate notifications, and some cellular and Wi-Fi connections. Opening an app and tapping to score isn't on that list."

related:
  - title: "Apple Watch golf scorecard without GPS"
    url: /apps/golf-caddie/guides/apple-watch-golf-scorecard-without-gps/
  - title: "Golf scorecard app without a subscription"
    url: /apps/golf-caddie/guides/golf-scorecard-app-without-subscription/

cta_heading: "Score 18 holes without draining your watch"
---
{%- include golf-caddie-vars.html -%}

| What runs during your round | Battery cost |
|---|---|
| GPS location (golf GPS apps, outdoor route tracking) | High: runs continuously |
| A workout session (live heart rate, calories) | Higher than scoring alone |
| Always On Display and screen brightness | Adds up over four or more hours |
| Cellular and Wi-Fi connections | Apple's Low Power Mode limits them to save power |
| Opening an app and tapping to score | Low |

## Will an 18-hole round drain your Apple Watch?

It depends on what's running. A round takes four hours or more, and the biggest drains are GPS location and workout tracking, which run the whole time. A scorecard app that never uses location, with workout tracking off, uses little battery. Apple publishes battery figures for each model, and they vary with use.

Apple's [battery page](https://www.apple.com/watch/battery/) lists tested battery life for each Apple Watch model, including outdoor workouts with GPS, and notes that results vary with use, settings, and signal. Your battery's age matters too: on the watch, open Settings, then Battery, to check its health.

## Will an Apple Watch SE last 18 holes of golf?

{% comment %}
TODO(owner): battery test. The statements below are your first-hand experience on one Apple Watch SE.
Replace them with a measured test when you can: watch model and age, watchOS version, battery health,
Workout Tracking setting, battery level at the first tee and after the 18th, and round length, with the date.
Until then, keep battery out of headlines and download boxes elsewhere on the site.
{% endcomment %}

It can, if GPS isn't running all round. Apple rates the Apple Watch SE 3 at up to 18 hours of battery, the shortest of its current watches, and a golf GPS app tracks your location for the whole four-plus hours. With a scorecard-only app and no GPS, my own SE lasts all 18 holes.

For comparison, Apple rates Series 12 at up to 24 hours and Ultra 4 at up to 50 hours ([Apple's battery page](https://www.apple.com/watch/battery/), November 2026), so a newer Series or Ultra has more battery to spare. That's still one golfer's watch, not a lab test: older watches and worn batteries can do worse.

If you golf with an SE, these help the most:

- **Use a scorecard app, not a GPS app,** on the watch. Get yardages from markers or a rangefinder instead.
- **Keep workout tracking light.** In {{ gc.short_name }}, set Workout Tracking to Off or Save Summary (details below).
- **Check battery health** in Settings, then Battery, on the watch, and start the round fully charged.
- **Turn on Low Power Mode** if your battery is older (see below).

You can also leave your iPhone in the golf bag and score on the watch: see [keep score on Apple Watch with your iPhone in the golf bag](/apps/golf-caddie/guides/apple-watch-golf-scorecard-without-gps/#can-you-leave-your-iphone-in-the-golf-bag). To see which apps run on an SE, read [which golf apps work on each Apple Watch](/apps/golf-caddie/guides/golf-app-apple-watch-se/).

{% include download-cta.html text="Score from your Apple Watch with no GPS running." %}

## What uses the most battery during a round of golf?

Location tracking and workout sessions use the most. Golf GPS apps check your position constantly to show yardages, and a workout keeps the heart rate sensor measuring. Always On Display, a bright screen, and cellular connections add more. Tapping in your score is a small cost by comparison.

What that means in practice:

- **GPS apps:** the convenience of yardages on your wrist costs the most battery.
- **Workout sessions:** useful for heart rate and calories, but they keep sensors active for the whole round.
- **Screen:** Always On Display keeps the screen lit between glances.
- **Background apps:** apps can refresh in the background even when you're not using them.

## How does Low Power Mode help on the golf course?

Low Power Mode turns off features you don't need while scoring: Always On Display, background heart rate and blood oxygen measurements, and heart rate notifications. It also limits some cellular and Wi-Fi connections. To turn it on, press the side button, tap the battery percentage, then tap Low Power Mode, per Apple's guide.

From [Apple's guide to extending battery life](https://support.apple.com/guide/watch/extend-the-battery-life-apd422aaa391/watchos):

1. Press the side button to open Control Center.
2. Tap the battery percentage, then tap **Low Power Mode**.
3. Tap **Turn On**, or **Turn On For** to choose how long. A few hours covers a round.

Apple also notes that other notifications may be delayed and emergency alerts may not arrive in Low Power Mode, so decide whether that's right for you. Your watch will offer to turn it on when the battery drops to 10 percent or lower.

## How do you set up {{ gc.short_name }} for the longest battery life?

{{ gc.short_name }} never uses location, so the main choice is its Apple Health setting. Its [Workout Tracking setting](/apps/golf-caddie/guides/apple-watch-golf-workout/) (on your iPhone) has three options: Off, Save Summary, and Full Session. Save Summary logs the round as a Golf workout when you end it, with no battery impact. Full Session runs a live Watch workout and uses the most battery.

{% include screenshot.html file="08-watch-battery" alt="Golf Caddie Quick Start on Apple Watch with buttons for 18 Holes, Front 9, and Back 9, under the caption Lasts your whole round" caption="Golf Caddie on Apple Watch never uses location, so scoring stays light on battery." %}

| Workout Tracking setting | What it does | Battery |
|---|---|---|
| Off | Scoring only | Lowest |
| Save Summary | Saves the round to Apple Health as a Golf workout when you tap End Round | No battery impact (per the app) |
| Full Session | Runs a workout on the Watch during the round: heart rate, calories, and steps | Most impact (per the app) |

Two more options if you're worried about battery: score on your iPhone instead (the iPhone scorecard is free), or, with Pro, add strokes from the iPhone Lock Screen without unlocking. Your Watch and iPhone stay in sync either way.

## Should you use a GPS app or a scorecard app on your watch?

Use a GPS app if you rely on yardages to pick clubs; expect to manage battery more closely. Use a scorecard-only app if you mainly want an accurate score and a battery that lasts. Many golfers combine a scorecard app with course markers or a rangefinder for distances. Both approaches are reasonable; it's a trade-off.

We cover that trade-off in detail in [Apple Watch golf scorecard without GPS](/apps/golf-caddie/guides/apple-watch-golf-scorecard-without-gps/). Scoring on the Apple Watch is part of {{ gc.short_name }} Pro, a one-time ${{ gc.pricing.pro_price }} (US price) after a {{ gc.pricing.trial_days }}-day free trial, with [no subscription](/apps/golf-caddie/guides/golf-scorecard-app-without-subscription/); see [what's free and what's Pro]({{ gc.urls.page }}#pricing).
