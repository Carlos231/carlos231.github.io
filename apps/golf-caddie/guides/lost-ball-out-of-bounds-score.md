---
title: "Lost ball or out of bounds: what to write on the scorecard"
html_title: "Lost Ball Penalty in Golf: How to Score It | Golf Caddie"
description: "Lost ball penalty in golf: one stroke and replay from where you hit it, or two strokes under Local Rule E-5. Worked holes show exactly what to write on a card."
permalink: /apps/golf-caddie/guides/lost-ball-out-of-bounds-score/
image: /assets/og/lost-ball-out-of-bounds-score.png
date: 2026-12-14
last_modified_at: 2026-12-14

answer: >-
  A lost ball or a ball out of bounds costs one penalty stroke, and you play
  again from where you hit it. Off the tee, your next shot is your third. If
  the course uses Local Rule E-5, you can instead drop near where the ball was
  lost for two penalty strokes, and your next shot is your fourth.

facts:
  caption: "Lost ball or out of bounds (Rules of Golf)"
  rows:
    - label: "Stroke and distance (Rule 18.2b)"
      value: "1 penalty stroke; play again from where the last stroke was made"
    - label: "Local Rule E-5, if the course adopts it"
      value: "2 penalty strokes; drop between where the ball was lost and the edge of the fairway"
    - label: "When a ball is lost"
      value: "Not found within 3 minutes of starting to search (Rule 18.2a)"
    - label: "Provisional ball"
      value: "Allowed when the ball might be lost or out of bounds (Rule 18.3)"

faq:
  - q: "How long can I look for a lost ball?"
    a: "Three minutes from when you or your caddie start searching (Rule 18.2a). After that the ball is lost, even if you find it a moment later."
  - q: "Can I use the two-stroke drop in any round?"
    a: "Only where the course or Committee has adopted Model Local Rule E-5. It's meant for casual and club play, not elite competitions. It can't be used for an [unplayable ball](/apps/golf-caddie/guides/unplayable-ball-score/) or for a ball known or virtually certain to be in a penalty area."
  - q: "Is a ball in a water hazard the same as a lost ball?"
    a: "No. If it's known or virtually certain the ball is in a penalty area, such as water marked with red or yellow stakes, you take penalty area relief under Rule 17 instead, which also costs one stroke but has different options."

related:
  - title: "How to keep score in golf"
    url: /apps/golf-caddie/guides/how-to-keep-score-in-golf/
  - title: "What is a good golf score?"
    url: /apps/golf-caddie/guides/what-is-a-good-golf-score/
  - title: "Stableford scoring explained"
    url: /apps/golf-caddie/guides/stableford-scoring-explained/

cta_heading: "Count the penalty strokes on every hole"
---
{%- include golf-caddie-vars.html -%}

## What is the penalty for a lost ball in golf?

One penalty stroke, and you play again from where you hit the lost ball. That's stroke and distance, the standard rule for a ball that's lost or out of bounds ([Rule 18.2b](https://www.randa.org/rog/the-rules-of-golf/rule-18)). If your tee shot is lost, you tee off again, and that next shot is your third stroke on the hole.

A ball is lost if it isn't found within three minutes of starting to search. Out of bounds means the ball has come to rest beyond the course boundary, usually marked with white stakes or lines. Both get the same penalty under the standard rule. A ball in water marked as a penalty area is different: that's Rule 17, covered in [how to score a ball in the water](/apps/golf-caddie/guides/penalty-area-water-hazard-score/).

{% include download-cta.html text="Count strokes, putts, and penalty strokes on every hole, so the card adds up." %}

## How do you score a lost ball off the tee?

Count the lost tee shot, add one penalty stroke, then count every shot from the second tee shot on. On a par 4 where the drive goes out of bounds, the second drive is your third stroke. Hit the green with the next shot and two-putt, and you write 6 for the hole: a double bogey.

| Stroke and distance, par 4 | Strokes | Running total |
|---|---|---|
| Tee shot, out of bounds | 1 | 1 |
| Penalty stroke | 1 | 2 |
| Second tee shot | 1 | 3 |
| Approach onto the green | 1 | 4 |
| Two putts | 2 | 6 |

If you hit a provisional ball after the first drive, and the first one turns out to be lost, the provisional becomes your ball in play with the same penalty ([Rule 18.3](https://www.randa.org/rog/the-rules-of-golf/rule-18)). The count is the same as above: the provisional drive was your third stroke.

## What is Local Rule E-5?

An optional rule a course can adopt to save time in casual and club play. Instead of going back, you drop between where the ball was lost or went out of bounds and the edge of the fairway, not nearer the hole, for two penalty strokes. It's in the R&A's [Model Local Rules](https://www.randa.org/en/rog/committee-procedures/8).

The same par 4 under E-5 adds up to the same score, which is the point: the R&A describes the relief as comparable to stroke and distance.

| Local Rule E-5, par 4 | Strokes | Running total |
|---|---|---|
| Tee shot, lost | 1 | 1 |
| Two penalty strokes, drop near the fairway | 2 | 3 |
| Approach onto the green | 1 | 4 |
| Two putts | 2 | 6 |

Check the scorecard or ask in the pro shop whether it applies. It can't be used for a ball in a penalty area, and it's not used in elite competitions.

## Should you hit a provisional ball?

Yes, whenever your ball might be lost outside a penalty area or out of bounds. Say "provisional" before you hit it, then play it from the same spot. If the original is found in bounds within three minutes, you pick up the provisional and play on with no penalty. If not, the provisional is in play.

It saves the walk back, which is the main reason Local Rule E-5 exists. Announcing it matters: under [Rule 18.3b](https://www.randa.org/rog/the-rules-of-golf/rule-18), a ball hit without saying it's a provisional becomes your ball in play under stroke and distance, even if the first one turns up.

## How do you count penalty strokes in a scorecard app?

Add them where the app keeps penalties, so the hole total is right and you can see later what penalties cost you. In {{ gc.short_name }}, each hole has its own penalties counter next to strokes and putts. For the out-of-bounds hole above, that's 3 strokes before the green, 2 putts, and 1 penalty: 6.

Under Local Rule E-5, the same hole is 2 strokes before the green, 2 putts, and 2 penalties, still 6. Keeping penalties separate is what makes them visible across a season: if you [export your rounds](/apps/golf-caddie/guides/export-golf-scores-spreadsheet/), `=SUM(K:K)` adds up every penalty stroke you've taken.

{% comment %}
TODO(owner): screenshot. A real hole in Golf Caddie with a penalty counted (strokes, putts, and penalties
filled in), from one of your own rounds.
{% endcomment %}

<small>Sources, checked December 14, 2026: the R&A's Rules of Golf, [Rule 18 (stroke and distance, lost ball, out of bounds, provisional ball)](https://www.randa.org/rog/the-rules-of-golf/rule-18), and [Model Local Rule E-5](https://www.randa.org/en/rog/committee-procedures/8) in the Committee Procedures.</small>
