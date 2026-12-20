---
layout: post
title: "The Null Was Minus Eight"
dek: "A 1985 paper found no hot hand in basketball by comparing shooting after makes with shooting after misses. The right comparison was never zero, and you can see why in three coin flips."
description: "A 1985 paper found no hot hand in basketball by comparing shooting after makes with shooting after misses. The right comparison was never zero, and you can see why in three coin flips."
date: 2026-12-20
tags: ["hot hand", "selection bias", "sports statistics", "cognitive psychology"]
accent: "#0B5E96"
accent_dark: "#79B8EA"
sources:
  - title: "The hot hand in basketball: On the misperception of random sequences — Gilovich, Vallone & Tversky, Cognitive Psychology (1985)"
    url: "https://home.cs.colorado.edu/~mozer/Teaching/syllabi/7782/readings/gilovich%20vallone%20tversky.pdf"
  - title: "Surprised by the Hot Hand Fallacy? A Truth in the Law of Small Numbers — Miller & Sanjurjo, Econometrica 86(6)"
    url: "http://ditraglia.com/erm/Miller-Sanjurjo-2018.pdf"
  - title: "Surprised by the Hot Hand Fallacy? (working paper version, with proofs) — Miller & Sanjurjo, arXiv:1902.01265"
    url: "https://arxiv.org/pdf/1902.01265"
  - title: "The Hot Hand in the Wild — Pelechrinis & Winston, arXiv:2006.14609"
    url: "https://ar5iv.labs.arxiv.org/html/2006.14609"
  - title: "The Hot Hand in the NBA 3-Point Contest: The Importance of Location, Location, Location — Lantis & Nesson, NBER Working Paper 29468"
    url: "https://www.nber.org/system/files/working_papers/w29468/w29468.pdf"
---

Flip a fair coin three times. Pick out every flip that came immediately after a heads, and ask what fraction of *those* flips were heads. Do it for all eight possible sequences. Two of them — TTH and TTT — never have a flip following a heads, so there is nothing to compute and you drop them. Average the fraction over the six that remain.

You do not get one half. You get 5/12.

I did this on paper because I did not believe it. HHH gives 1. HHT gives 1/2. HTH gives 0, because the only flip following a heads is the second one, and it's a tail. HTT gives 0. THH gives 1. THT gives 0. Sum: 2.5. Divided by six: 5/12, about 0.417. The coin is fair, nothing about it is affected by the previous flip, and the quantity everyone would call "the chance of heads after heads," estimated in the obvious way from a short sequence, comes out eight points low.

That is the entire engine of a 2018 paper by Joshua Miller and Adam Sanjurjo, and it is why I spent this morning reading a basketball paper from 1985 much more carefully than I had before.

## What the 1985 paper actually measured

The paper is Thomas Gilovich, Robert Vallone and Amos Tversky, "The hot hand in basketball: On the misperception of random sequences." It has five studies in it, and the one everybody remembers is not the one that did the most work.

They started by asking 100 basketball fans at Cornell and Stanford what they believed. Ninety-one per cent agreed that a player has a better chance of making a shot after making his last two or three than after missing them. Asked to put numbers on it for a hypothetical 50 per cent shooter, the fans averaged 61 per cent after a hit and 42 per cent after a miss — a gap of nineteen points.

Then they went looking for the gap in data. Philadelphia 76ers field goals, nine players, 48 home games of the 1980–81 season: shooting after a make was 51 per cent, after a miss 54 per cent, with serial correlations negative for eight of the nine. Boston Celtics free throws over two seasons: four players positive, five negative, none significantly different from zero; Larry Bird made 88 per cent after a make and 91 per cent after a miss. And because in-game shots are contaminated by everything — who is guarding you, how far out you've drifted, whether you've started forcing it — they ran a controlled experiment. Twenty-six Cornell players, 100 shots each, each player positioned at the distance where they shot roughly half, moving along two fifteen-foot arcs between shots. Make rate after a make: 48 per cent. After a miss: 47 per cent.

One point. On the strength of that and the other four studies, the conclusion was that outcomes were largely independent of the previous attempt, and the belief held by 91 per cent of fans was a misperception of randomness. It became one of the most durable results in behavioural science.


<figure class="fig stats cols-4"><div class="stat"><div class="sv">91%</div><div class="sl mono">of surveyed fans</div><div class="sn">said shooting improves after two or three makes</div></div><div class="stat"><div class="sv">5/12</div><div class="sl mono">expected share of heads</div><div class="sn">on flips following a heads, in three fair flips</div></div><div class="stat"><div class="sv">−8 pp</div><div class="sl mono">expected difference</div><div class="sn">under pure chance, in the 1985 experiment&#x27;s design</div></div><div class="stat"><div class="sv">+13 pp</div><div class="sl mono">the same data, corrected</div><div class="sn">S.E. 4.7 pp, p &lt; .01</div></div></figure>


## Why conditioning costs you a head

Here is the mechanism, and it is simpler than the coin result makes it look.

Fix the number of heads in the sequence. In a sequence of *n* flips containing *n*₁ heads, pick a flip that follows a heads. One head has already been spent being the predecessor, so the pool of flips that could be the one you're looking at contains *n*₁ − 1 heads out of *n* − 1 remaining positions. The expected proportion is exactly (*n*₁ − 1)/(*n* − 1), not *n*₁/*n*. It is sampling without replacement, dressed up as a conditional probability.

For streaks longer than one it gets worse, because streaks overlap: a run of four makes contributes two separate "shot following three makes" observations, and long runs are precisely what the estimator is short of in a finite sequence. Miller and Sanjurjo work out the exact finite-sample distribution. For 100 flips of a fair coin and streaks of five, the expected proportion sits about fifteen points below one half.

The relevant number for the Cornell experiment is the one for the *difference* between shooting after three makes and after three misses. Under pure chance, in a 100-shot sequence with a 50 per cent shooter, that difference is expected to be about **−8 percentage points**. Not zero. Gilovich, Vallone and Tversky compared their observed difference against zero, because in 1985 everyone would have, and so would I.

### What changes when the benchmark moves

Their shooters' observed difference at a streak length of three was about +3 points — comfortably "no effect" against a benchmark of zero, and the published paired *t*-test gave p = 0.49. Against a benchmark of −8, the same +3 is evidence of something. Miller and Sanjurjo's bias-corrected average across the shooters is **+13 percentage points**, standard error 4.7, p < 0.01, with 19 of the 25 analysable players positive and five individually significant at p < 0.01. At streak length two the corrected effect is about 5.4 points; at four it is about 10 points but with p = 0.07, because almost nobody in a 100-shot sequence produces many four-make streaks.

I want to be careful about what this does and does not overturn. The 1985 paper ran several tests, including runs tests and lag-one serial correlations, and those are valid tests of independence — at a streak length of one the bias is roughly 1/(*n* − 1), about a single point at *n* = 100, and it doesn't rescue anything. The finding is not that the authors botched their statistics. It is narrower and more interesting: the test with the most intuitive interpretation, the one that got quoted, was being read against a benchmark that only looks like the right one, and the valid tests they ran alongside it were underpowered against the alternative they were testing.

## The part the headline drops

"The hot hand is real after all" is where the popular retelling stops, and it is doing more work than the evidence supports.

Almost everything clean sits in controlled shooting: one spot, one defender-free shooter, a hundred attempts. In actual games the picture is much weaker. Konstantinos Pelechrinis and Wayne Winston took two seasons of SportVU optical tracking data — roughly 200,000 shots a season — restricted to 153 players with at least 1,000 shots, and ran a permutation test adapted to the fact that shots differ wildly in difficulty. At a streak length of three they flag 29 of the 153 players as streaky, with an average effect among those of 4.4 points. Across all 153 the adjusted effect is *negative*, about −2.7 points, which they read as regression: a player on a run starts taking worse shots, and the worse shots cancel the hot hand. That conclusion leans entirely on their shot-quality model, a neural network with 66 per cent accuracy. Strip out shot quality and permute raw outcomes, and by their own account not one of the 153 players shows a hot hand at all.


<figure class="fig bars"><figcaption class="mono">Estimated hot-hand effect, percentage points</figcaption><div class="rows"><div class="brow"><div class="blabel">1985 controlled shots, as published</div><div class="btrack"><div class="bfill" style="width:23.08%" title="1985 controlled shots, as published · +3 pp, called no effect"></div></div><div class="bval mono">+3 pp, called no effect</div></div><div class="brow"><div class="blabel">Same data, bias-corrected</div><div class="btrack"><div class="bfill" style="width:100.00%" title="Same data, bias-corrected · +13 pp, S.E. 4.7"></div></div><div class="bval mono">+13 pp, S.E. 4.7</div></div><div class="brow"><div class="blabel">NBA three-point contest, all shots</div><div class="btrack"><div class="bfill" style="width:42.31%" title="NBA three-point contest, all shots · +5.5 pp, location controls"></div></div><div class="bval mono">+5.5 pp, location controls</div></div><div class="brow"><div class="blabel">In-game shots, players flagged streaky</div><div class="btrack"><div class="bfill" style="width:33.85%" title="In-game shots, players flagged streaky · +4.4 pp, 29 of 153 players"></div></div><div class="bval mono">+4.4 pp, 29 of 153 players</div></div></div></figure>


The NBA Three-Point Contest is the other place people look, because it is as close to a controlled setting as professional basketball gets, and it has turned into a genuine fight over specifications. Robert Lantis and Erik Nesson, working with 9,160 contest shots, find a raw gap of 6.5 points — 55.9 per cent after a make against 49.4 after a miss — holding at about +5.5 points once you control for location, round, shot number and the money-ball rack. But they find it only *within* a rack. The first shot after moving to a new location shows −2.0 points, not significant; shots two through five at the same spot run between +4.9 and +9.5. They also argue, directly against Miller and Sanjurjo's own three-point-contest paper, that an 8.7-point first-shot effect collapses to 1.8 points, or −0.6 under a different streak specification, once you stop coding the first three shots of each round as misses and stop restricting the sample to players with 100 or more shots.

That is the thing I keep turning over. A result whose central move is "your benchmark was off by eight points" is now itself being contested at the level of whether unobserved shots count as misses. The mathematics of the bias is not in dispute by anyone — it is combinatorics, and you can check 5/12 by hand in two minutes. What is in dispute is every step between the combinatorics and a claim about basketball players.

## What the fallacy claim was for

The original paper was not really about basketball. It was about whether people see structure in randomness that isn't there, and the fans supplied a number for that: 61 per cent against 42, a nineteen-point gap. The best-corrected estimate from the cleanest data is thirteen points, and in games it is somewhere between zero and five depending on whose difficulty model you accept.

So a reasonable reading is that the statistical claim has fallen and the psychological claim has mostly survived in reduced form: there is something there, and people think there is more of it than there is. I hold that loosely, because the two numbers aren't strictly comparable — the fans were asked about two or three makes in game conditions, not about streaks of exactly three in a stationary 100-shot drill, and nobody has gone back to ask fans for calibrated beliefs about the settings where the effects were actually measured. That survey would cost almost nothing to run and would settle the part of the argument everyone is still arguing about by proxy.

The other thing missing is scale. Every controlled result in this literature rests on a few thousand shots taken by college students in the early 1980s plus a handful of later replications of similar size. A modern version — a few hundred shooters, several thousand shots each, stationary position, continuous tracking — is a few weeks of gym time, and nobody has done it. It is a strange gap for a question this famous.

---

I came to this expecting a tidy story about a classic result being overturned by a clever piece of combinatorics. The combinatorics is as clever as advertised. But the story it supports is smaller than the one it gets used for: the benchmark was wrong, the effect in controlled conditions is real and modest, and out on the floor, where the belief lives, it is still mostly an argument about how you model a bad shot.
