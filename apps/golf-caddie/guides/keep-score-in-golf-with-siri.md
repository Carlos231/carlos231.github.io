---
title: "Keep score in golf with Siri: the exact phrases that work"
html_title: "Keep Score in Golf With Siri (Exact Phrases) | Golf Caddie"
description: "Can Siri keep score in golf? Yes, with Golf Caddie. The exact Siri phrases for strokes, putts, penalties, and your score, hands-free on iPhone and Apple Watch."
permalink: /apps/golf-caddie/guides/keep-score-in-golf-with-siri/
image: /assets/og/keep-score-in-golf-with-siri.png
date: 2026-10-27
last_modified_at: 2026-11-16

answer: >-
  Siri can keep score in golf with Golf Caddie Pro. Say "Add a stroke in Golf
  Caddie," "Add a putt in Golf Caddie," or "Next hole in Golf Caddie," and Siri
  updates your scorecard in the background, on iPhone or Apple Watch. Ask "What
  is my round score in Golf Caddie?" to hear your total and score against par.

faq:
  - q: "Do I need to open the app first?"
    a: "No. Siri updates your scorecard in the background, and the change shows up on your iPhone, Apple Watch, and [Lock Screen Live Activity](/apps/golf-caddie/guides/golf-scorecard-lock-screen/) right away. You do need a round in progress; if there isn't one, Siri tells you to start a round first."
  - q: "Does Siri scoring work in the free version?"
    a: "Siri scoring is part of Golf Caddie Pro, and it's included in the free 14-day trial. Without Pro, Siri replies: \"Siri shortcuts require Golf Caddie Pro. Upgrade in the Settings tab.\""
  - q: "Can I say it differently?"
    a: "Each command accepts a few built-in variations, like \"Log a stroke in Golf Caddie\" or \"My score in Golf Caddie.\" Always include \"in Golf Caddie\" so Siri knows which app you mean."
  - q: "Why did Siri say my strokes are locked?"
    a: "Once a hole has putts, Golf Caddie locks its strokes so a stray command can't change them. Siri replies \"Strokes are locked on hole 4 because you already added putts.\" To change strokes, set putts back to zero in the app first."

related:
  - title: "Apple Watch golf scorecard without GPS"
    url: /apps/golf-caddie/guides/apple-watch-golf-scorecard-without-gps/
  - title: "How to keep score in golf"
    url: /apps/golf-caddie/guides/how-to-keep-score-in-golf/
  - title: "How to track putts"
    url: /apps/golf-caddie/guides/how-to-track-putts/

cta_heading: "Score your next round hands-free"
---
{%- include golf-caddie-vars.html -%}

| Say this | What it does | Also accepts |
|---|---|---|
| "Start a quick round in {{ gc.short_name }}" | Starts an 18-hole Quick Start round | "Quick start in {{ gc.short_name }}" |
| "Start a back 9 holes round in {{ gc.short_name }}" | Starts a nine-hole round on holes 10–18 | "Start a front 9 holes round…" for holes 1–9 |
| "Add a stroke in {{ gc.short_name }}" | Adds a stroke on the current hole | "Add stroke…", "Log a stroke…" |
| "Add a putt in {{ gc.short_name }}" | Adds a putt on the current hole | "Log a putt…" |
| "Add a penalty in {{ gc.short_name }}" | Adds a penalty stroke on the current hole | "Log a penalty…" |
| "Next hole in {{ gc.short_name }}" | Moves to the next hole | "Go to next hole…" |
| "What hole am I on in {{ gc.short_name }}" | Tells you the hole, par, and your score so far | "Current hole…" |
| "What is my round score in {{ gc.short_name }}" | Tells you your total and score vs par | "What is my score…", "My score…" |
| "What is my hole score in {{ gc.short_name }}" | Tells you the current hole's score in golf terms | "Current hole score…" |

## Can Siri keep score in golf?

Yes, with a scorecard app that supports Siri. {{ gc.short_name }} has 8 Siri commands that start rounds, add strokes, putts, and penalties, move to the next hole, and tell you your score. They work on iPhone and Apple Watch without opening the app. Siri scoring is part of {{ gc.short_name }} Pro, and it's included in the free trial.

{% include screenshot.html file="02-siri-watch" alt="Siri on iPhone showing the request Add a stroke in Golf Caddie, with the Golf Caddie Apple Watch scorecard for hole 6 alongside" caption="Say “Add a stroke in Golf Caddie” and the scorecard updates on your iPhone and Apple Watch." %}

Every command needs "in {{ gc.short_name }}" at the end, so Siri knows which app to use. The table above lists each phrase exactly as the app understands it, with the variations it also accepts.

{% include download-cta.html text="Keep score by voice with Siri on iPhone and Apple Watch." %}

## How do you start a round with Siri?

Say "Start a quick round in {{ gc.short_name }}" to start an 18-hole round with every hole set to par 4. For [nine holes](/apps/golf-caddie/guides/golf-scorecard-app-9-holes/), say "Start a front 9 holes round in {{ gc.short_name }}" or "Start a back 9 holes round in {{ gc.short_name }}". Siri confirms the round has started and wishes you good luck.

Quick Start rounds are named "Quick Round". If you want the course name and exact pars from the first hole, start the round in the app instead, then use Siri for the scoring.

## How do you add strokes, putts, and penalties by voice?

Say "Add a stroke in {{ gc.short_name }}" after each shot, "Add a putt in {{ gc.short_name }}" for each putt, and "Add a penalty in {{ gc.short_name }}" for [a penalty stroke](/apps/golf-caddie/guides/lost-ball-out-of-bounds-score/). Siri confirms each one with the running count, for example "Stroke added. Hole 4: 2 strokes." Say "Next hole in {{ gc.short_name }}" when you walk off the green.

The replies follow the same pattern:

- **Stroke:** "Stroke added. Hole 4: 2 strokes."
- **Putt:** "Putt added. Hole 4: 2 putts."
- **Penalty:** "Penalty added." followed by the hole and its penalty count.
- **Next hole:** "Moving to hole 5." On the last hole, Siri tells you you're already there.

As in the app, strokes on a hole lock once you've added a putt, so a stray "add a stroke" can't change a finished hole.

## How do you check your score with Siri?

Ask "What is my round score in {{ gc.short_name }}" for your total and where you stand against par, or "What is my hole score in {{ gc.short_name }}" for the current hole in golf terms like [birdie or bogey](/apps/golf-caddie/guides/how-to-keep-score-in-golf/#what-do-birdie-par-and-bogey-mean). "What hole am I on in {{ gc.short_name }}" reads back the hole, its par, and what you've scored on it.

Example replies, in the format the app uses:

- **Round score:** "Quick Round: 13 total, 1 over par after 3 holes. Bogey."
- **Hole score:** "Hole 3: Bogey. 5 total, par 4."
- **What hole:** "Hole 4, par 4, 2 strokes, 1 putt, Birdie."

## Does Siri scoring work on Apple Watch?

Yes. The same commands work on Apple Watch, and your iPhone, Watch, and Lock Screen Live Activity stay in sync, so a stroke added by voice on your wrist shows up everywhere. Use Siri on the Watch the way you normally do. The {{ gc.short_name }} Watch app is part of Pro, like Siri scoring.

Siri works in the background on both devices, so you don't need to open {{ gc.short_name }} or look at a screen to add a stroke. For the full Watch setup, see [Apple Watch golf scorecard without GPS](/apps/golf-caddie/guides/apple-watch-golf-scorecard-without-gps/), and to make your watch last the round, [Apple Watch battery for 18 holes](/apps/golf-caddie/guides/apple-watch-battery-golf-round/).

## When is voice faster than tapping?

Voice helps most when your hands are busy or your phone is in the bag: walking to the ball, wearing gloves, or riding in a cart. Say the command as you go and keep moving. Tapping is quicker when you're already looking at the screen, so most golfers mix both. Your scorecard is the same either way.

Siri scoring, the Apple Watch app, and the Lock Screen Live Activity come with {{ gc.short_name }} Pro, a one-time ${{ gc.pricing.pro_price }} (US price) after a {{ gc.pricing.trial_days }}-day free trial. The iPhone scorecard is free. See [what's free and what's Pro]({{ gc.urls.page }}#pricing).
