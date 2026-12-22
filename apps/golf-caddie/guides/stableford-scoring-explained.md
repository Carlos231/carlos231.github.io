---
title: "Stableford scoring explained, with a worked scorecard"
html_title: "Stableford Scoring Explained: Points Table | Golf Caddie"
description: "Stableford scoring explained: the official points table, how handicap strokes change it, and a worked card converted from an ordinary stroke-play scorecard."
permalink: /apps/golf-caddie/guides/stableford-scoring-explained/
image: /assets/og/stableford-scoring-explained.png
date: 2026-12-07
last_modified_at: 2026-12-07

answer: >-
  Stableford scores each hole in points instead of strokes. Par earns 2
  points, a birdie 3, an eagle 4, and a bogey 1. A double bogey or worse
  earns 0, so one bad hole can't wreck your round. The highest total wins. In
  handicap Stableford, your handicap strokes come off each hole's score first.

facts:
  caption: "Stableford points (Rules of Golf, Rule 21.1b)"
  rows:
    - label: "Four under par"
      value: "6 points"
    - label: "Three under (albatross)"
      value: "5 points"
    - label: "Two under (eagle)"
      value: "4 points"
    - label: "One under (birdie)"
      value: "3 points"
    - label: "Par"
      value: "2 points"
    - label: "One over (bogey)"
      value: "1 point"
    - label: "Two or more over, or no score"
      value: "0 points"

faq:
  - q: "What's a good Stableford score?"
    a: "36 points means you played to your handicap: 2 points a hole, net par on every hole, over 18 holes. More than 36 means you beat your handicap. In scratch Stableford, with no handicap strokes, 36 means you shot par."
  - q: "Do I have to finish every hole in Stableford?"
    a: "No. Once your score can only earn 0 points, you can pick up. Rule 21.1b encourages it for pace of play. On the card, write no score or any score that earns 0 points."
  - q: "Is modified Stableford the same thing?"
    a: "No. Modified Stableford is a different points scale that some events use. The table on this page is the standard one in the Rules of Golf, so check your event's terms if it says modified."

related:
  - title: "How to keep score in golf"
    url: /apps/golf-caddie/guides/how-to-keep-score-in-golf/
  - title: "What circles and squares mean on a golf scorecard"
    url: /apps/golf-caddie/guides/golf-scorecard-circles-and-squares/
  - title: "Export golf scores to a spreadsheet"
    url: /apps/golf-caddie/guides/export-golf-scores-spreadsheet/

cta_heading: "Keep the strokes. Work out the points later."
---
{%- include golf-caddie-vars.html -%}

## How does Stableford scoring work?

Stableford scoring compares your score on each hole with a fixed target, usually par, and gives you points. Par is worth 2, each stroke under par adds a point, and a bogey is worth 1. Anything worse than a bogey scores 0. You add the points up, and the highest total wins.

The full table is in the Rules of Golf, [Rule 21.1b](https://www.randa.org/rog/the-rules-of-golf/rule-21), and it's at the top of this page. The point of the format is that a disaster hole costs you at most the 2 points par would have earned, not a pile of strokes. You can [pick up](/apps/golf-caddie/guides/do-gimmes-count-in-golf/) and move on.

{% include download-cta.html text="Count your strokes hole by hole, then turn them into Stableford points." %}

## How do you score Stableford from a normal scorecard?

Work hole by hole. Subtract par from your score to get how many over or under par you were, then look up the points: 2 for par, 1 for a bogey, 0 for a double bogey or worse, and one extra point for each stroke under par. Add the 18 numbers together.

Here's the front nine of an ordinary stroke-play card, converted. It's an example round, not a real one.

| Hole | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | Out |
|---|---|---|---|---|---|---|---|---|---|---|
| Par | 4 | 3 | 5 | 4 | 4 | 3 | 5 | 4 | 4 | 36 |
| Score | 5 | 3 | 4 | 7 | 4 | 4 | 6 | 3 | 5 | 41 |
| vs par | +1 | 0 | −1 | +3 | 0 | +1 | +1 | −1 | +1 | +5 |
| Points | 1 | 2 | 3 | 0 | 2 | 1 | 1 | 3 | 1 | 14 |

Five over par for the nine is 14 points. The triple bogey on the 4th cost three strokes against par in stroke play, but only the 2 points a par would have earned here, the same as any hole that missed par by two or more.

If you keep score with circles and squares, the marks map straight to points: a circle is 3, a double circle 4 or more, a plain number 2, a square 1, and a double square 0. See [what circles and squares mean on a golf scorecard](/apps/golf-caddie/guides/golf-scorecard-circles-and-squares/).

## How do handicap strokes work in Stableford?

In handicap Stableford, you take your handicap strokes off the hole scores before awarding points. Each hole has a stroke index from 1 to 18 on the scorecard. With a playing handicap of 10, you get one stroke on stroke index 1 to 10. A net par on those holes still earns 2 points.

So on a stroke index 4 hole, a bogey becomes a net par and earns 2 points instead of 1. A double bogey becomes a net bogey and earns 1 instead of 0. With a playing handicap over 18, you get a second stroke starting from stroke index 1, which the R&A's [stroke index rules](https://www.randa.org/en/roh/appendices/appendix-e) count as stroke index 19.

The same front nine, with a playing handicap of 10 and these stroke indexes:

| Hole | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | Out |
|---|---|---|---|---|---|---|---|---|---|---|
| Stroke index | 7 | 17 | 3 | 1 | 11 | 15 | 5 | 13 | 9 | |
| Strokes received | 1 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 1 | 5 |
| Net vs par | 0 | 0 | −2 | +2 | 0 | +1 | 0 | −1 | 0 | |
| Points | 2 | 2 | 4 | 0 | 2 | 1 | 2 | 3 | 2 | 18 |

Eighteen points on nine holes is net par for the nine: 41 strokes minus 5 handicap strokes is 36. In a competition, the Committee works out the points from the scores on your card ([Rule 21.1b(2)](https://www.randa.org/rog/the-rules-of-golf/rule-21)). On a casual round, you do it yourself.

## What's a good Stableford score?

36 points over 18 holes means you played to your handicap, because net par on every hole is 2 points × 18. Anything above 36 beat your handicap. For how handicaps compare across golfers, see [what is a good golf score](/apps/golf-caddie/guides/what-is-a-good-golf-score/). In scratch Stableford, with no handicap strokes, 36 points means even par.

For nine holes, the matching target is 18 points. If you're tracking how you're doing over a season, points are a fairer measure than gross score on days when one blow-up hole would otherwise hide a good round.

## Can you score Stableford in an app?

Some golf apps have a Stableford mode. {{ gc.short_name }} doesn't: it records your strokes, putts, and penalties and shows your score against par on each hole, which is everything Stableford needs. You convert at the end with the table above, or let a spreadsheet do it.

If you [export your rounds to a spreadsheet](/apps/golf-caddie/guides/export-golf-scores-spreadsheet/), the `hole_vs_par` column turns into scratch Stableford points with one formula: `=MAX(0, 2 - M2)` for the hole in row 2, filled down. Sum the column for each round. For handicap Stableford, add a column with the strokes you receive on each hole and use `=MAX(0, 2 - (M2 - N2))`, with the strokes in column N.

{% comment %}
TODO(owner): screenshot. If you play a Stableford round, add a real exported round opened in Numbers or Excel
with the points column filled in by the formula above.
{% endcomment %}

<small>Sources, checked December 7, 2026: the R&A's [Rules of Golf, Rule 21.1 (Stableford)](https://www.randa.org/rog/the-rules-of-golf/rule-21) and [Rules of Handicapping, Appendix E (stroke index allocation)](https://www.randa.org/en/roh/appendices/appendix-e).</small>
