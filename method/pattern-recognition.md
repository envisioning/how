---
title: "A pattern is where independent models agree"
summary: "We compare every signal with every other one and count how many models found it."
group: model
order: 3
---

# A pattern is where independent models agree

For us a pattern means agreement. When models that work on their own return the same claim, that claim is a pattern. We call this convergence.

## How we find it

- We compare every signal with every other signal in a similarity matrix, to find where the models say the same thing. Matching signals become one, and the merged signal keeps the number of models that found it.
- In a typical scan, 30 to 40% of the signals converge. The rest come from one model only. Those are the [long tail](/how/method/weak-signals).
- A stronger reasoning model then reads all the signals and proposes clusters. The clusters show where the models agree and where they disagree.
- We use the same clustering outside scans. At two events with more than 150 parallel sessions, we grouped the sessions into themes and challenges.

## What we learned

Our first similarity check compared words only, with no vector maths. We called it simplistic ourselves. The reasoning model that proposes clusters came later.

Convergence is not fixed. Run the same scan again and the scores move a little.

We once described this step as comparing signals across sectors and across time. We have no separate step that compares sectors. To compare over time, we run the same scan type again later.
